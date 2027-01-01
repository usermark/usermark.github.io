---
title: '[Windows] NAS 資料備份'
date: 2027-01-01 07:29:45
tags:
  - NAS
  - Btrfs
  - VMware
  - rclone
---

要在 windows 底下，定期將 Btrfs 外接硬碟中的資料備份到 NTFS 硬碟。
一開始是安裝 WinBtrfs，但遇到 windows 11 的安全模式，無法找到硬碟，便放棄，改用 VMware 建立一台 Xubuntu 虛擬機，來讀取 Btrfs 外接硬碟。
<!--more-->

建好 Xubuntu 虛擬機後，選「VM」>「Removable Devices」>「你的外接硬碟」>「Connect」

![](/assets/vmware.png)

開啟終端機模擬程式，輸入指令安裝 Btrfs 工具
```sh
sudo apt update
sudo apt install btrfs-progs
```

確認硬碟並掛載
```sh
lsblk
sudo mkdir -p /mnt/btrfs
sudo mount -t btrfs /dev/sdb /mnt/btrfs
```
注意：/dev/sdb 要換成實際的 Btrfs 分割區

安裝 SSH Server，讓 Host 端，也就是 windows 主機能走區網連進來操作
```sh
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

確認 Xubuntu 的 IP
```sh
hostname -I
```

回到 windows 主機，使用 rclone 開始進行備份前的設定

輸入指令後，host 輸入 Xubuntu 的 IP，Storage 選擇 sftp
```sh
rclone config
```

設定好後輸入指令測試 SSH SFTP 是否正常，其中 xubuntu 是前面設定的 name

```sh
rclone lsd xubuntu:/mnt/btrfs
```

執行備份到 NTFS，假設 Windows 備份位置為 D:\backup

```sh
rclone copy xubuntu:/mnt/btrfs D:\backup -P
```

使用 copy 指令，可以保留目的端也就是 NTFS 的舊資料。
備份完成後，可以用 check 比較來源與目的地檔案內容，確認都有備份到。

```sh
rclone check xubuntu:/mnt/btrfs D:\backup --one-way -P
```