# Quick Backup · 快速备份

在单人世界里，按 Esc 备份当前进度。想回到之前的世界时，按截图和时间挑选存档。

**[下载 Quick Backup 1.0.0（JAR）](https://github.com/jiangshanssy/QuickBackup/releases/download/v1.0.0/QuickBackup-1.0.0-fabric-26.4.1.jar)** · [所有版本](https://github.com/jiangshanssy/QuickBackup/releases)

## 安装

适用于 Minecraft Java 版 **26.4.1**，需要 Java 25 和 Fabric Loader 0.20.0 或更高版本。关闭游戏，将下载的 JAR 放进当前游戏实例的 `mods` 文件夹，只保留一个版本。无需解压，界面为中文。

## 保存与恢复

- 在暂停菜单或世界列表手动备份。睡醒、切换维度、完成重要进度时会自动备份，连续游玩 20 分钟没有新备份时会补存一次。
- 在暂停菜单、世界列表或死亡界面选择读档。**恢复会覆盖当前世界**，如需保留当前进度，请先备份。
- 默认使用 AUTO。普通 Windows NTFS 分区使用 ZSTD 增量备份，支持克隆的卷可以共享文件数据。显示的空间可能包含共享数据。

![读取存档，查看预览、时间、空间和存储模式](images/restore.png)

## 管理槽位

在读档界面点左上角的「编辑」，可增减槽位、切换类型或关闭槽位。默认一个手动槽和五个自动槽，至少保留一个手动槽。同类槽位用完后会覆盖其中最早的备份。

![编辑手动和自动槽位](images/slots.png)

世界瘦身默认关闭。低活跃区块也可能有建筑，使用前请另存一份独立的完整备份。

## English

Client-side Fabric mod for singleplayer worlds in Minecraft Java 26.4.1. Install the release JAR in your instance’s `mods` folder with Java 25 and Fabric Loader 0.20.0+. The interface is in Chinese. Use the pause menu to back up your world. Restoring replaces the current world. Keep an independent backup before trimming chunks.

## 授权

保留所有权利（All Rights Reserved）。本仓库仅提供发布说明和截图，模组通过 Releases 分发。随 JAR 提供的 zstd-jni 和 Zstandard 遵循各自的许可，详见包内的 `licenses` 目录。
