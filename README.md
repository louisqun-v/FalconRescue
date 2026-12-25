# 猎鹰安全数据恢复急救箱 v1.0.0

**猎鹰安全数据恢复急救箱（FalconRescue）** 是一款面向个人与企业数据应急响应的专业数据恢复、磁盘容错备份与受损文件抢救工具，支持 **Windows 7 SP1 / Windows 10 / Windows 11** 及 **Windows Server 2008 R2 – 2025（64 位）** 系统。

## 核心能力

- **误删、格式化与丢失分区深度恢复**：支持误删除、清空回收站、误格式化、分区表损坏及 RAW 分区的只读深度扫描；覆盖 NTFS、FAT16/FAT32、exFAT、ReFS、APFS、HFS+、ext2/3/4、XFS、Btrfs、UFS、ISO/UDF 等 15+ 种文件系统及百余种文件特征雕刻，支持**边扫边看、按目录或类型筛选与内存无痕实时预览**。
- **源盘只读保护与防覆盖拦截**：全程以只读方式扫描源盘，导出恢复文件、制作镜像或抢救结果时自动按物理磁盘级强制拦截写回源盘，防止二次破坏待恢复数据；系统盘数据丢失场景支持直接从 U 盘运行免安装便携版。
- **磁盘健康诊断与坏道容错镜像备份**：支持读取硬盘 S.M.A.R.T. 硬件健康指标与异常预警；针对老化或存在坏道的硬盘提供多阶段自适应跳过坏道的容错镜像备份，并支持直接挂载 .img / .vhd / .vhdx / .vmdk / .vdi / .qcow2 / .e01 / .dmg 等磁盘镜像扫描恢复。
- **多盘 RAID 虚拟重组与系统历史卷影**：支持多盘 RAID 0 / RAID 5 / RAID 6 / JBOD / 存储池参数自动识别、奇偶校验与虚拟重组，支持扫描 Windows 系统卷影副本（VSS）找回被修改或覆盖前的历史版本。
- **损坏文件修复与勒索受损残存抢救**：支持受损图片、Office 文档、PDF、压缩包、断电 MP4/MOV 视频及数据库残页结构修复；支持在遭受勒索破坏的目录中检索并抢救未加密备份、临时文件及部分加密残存内容。
- **可信安全空间加密备份与微信记录恢复**：支持使用高强度自定义大小写密码创建 .flcvault 加密安全备份，支持 BitLocker / LUKS / VeraCrypt 加密卷内存只读解锁扫描，以及本地 PC 微信聊天记录专项扫描恢复。
- **客户端在线一键升级**：内置在线版本检测与国内多线路智能加速，自动匹配安装版或 U 盘便携版，经 SHA-256 与企业数字签名双重核验后一键完成升级。

## 软件界面预览

### 1. 主界面 — 磁盘分区选择与专项恢复工具
![主界面](https://raw.githubusercontent.com/louisqun-v/FalconRescue/main/screenshots/01_home.png)

### 2. 扫描与恢复工作台 — 目录/类型导航、可恢复度评估与文件实时预览
![扫描与恢复工作台](https://raw.githubusercontent.com/louisqun-v/FalconRescue/main/screenshots/02_workspace.png)

### 3. 诊断与抢救中心 — S.M.A.R.T. 硬盘健康检测、损坏文件修复、勒索抢救与坏道容错备份
![诊断与抢救中心](https://raw.githubusercontent.com/louisqun-v/FalconRescue/main/screenshots/03_diagnostics.png)

## 下载与校验清单

- **数字签名认证**：CN=北京猎鹰安全科技有限公司
- **最新版本下载**：https://github.com/louisqun-v/FalconRescue/releases/latest

| 安装包文件名 | 适用场景 | 大小 | SHA-256 |
|---|---|---|---|
| `FalconRescue-Setup-1.0.0-x64.exe` | 标准安装版（桌面/服务器常规安装） | 11.13 MB | `6ff8204707c24f42453f57ee7f0afb1e20d445ba22c08cd105ee6247e8091cd2` |
| `FalconRescue-Portable-1.0.0-x64.exe` | U 盘免安装便携自释放版（应急现场免写系统盘） | 11.05 MB | `05f04f5cc1c29a9fbe75b33300336d0f0a80f5180e597aea9987fba741812577` |
| `FalconRescue-Portable-1.0.0-x64.zip` | 绿色免安装压缩包 | 17 MB | `cbf9cb3e6cf686226d01111e4f82a86bd270317e95e4c9bf0bf05c93f088d0a3` |