# 稀饭桌宠 Windows 下载

本仓库只用于发布稀饭桌宠（Windows 64 位）正式安装包、校验文件与自动升级版本清单，不包含产品源码。

## 最新版本：稀饭桌宠 2.2.1 家庭合集版（超轻量二合一）

爸爸和妈妈二合一原生超轻量桌面程序，安装包体积仅 **`21.3 MB`**，支持**听歌 K 歌双宠演唱会歌词互动**与**软件一键自动升级**，只需安装一次即可按需单开或同屏双开陪伴。

- **安装包下载**：[Xifan-FamilyPet-Setup-2.2.1.exe](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.2.1/Xifan-FamilyPet-Setup-2.2.1.exe)（`21.3 MB`）
- **SHA-256 校验文件**：[SHA256SUMS-family-2.2.1.txt](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.2.1/SHA256SUMS-family-2.2.1.txt)
- **自动升级清单**：[latest.json](https://raw.githubusercontent.com/chenxuanyo-bot/xifan-downloads/main/latest.json)
- **Release 页面**：[family-v2.2.1](https://github.com/chenxuanyo-bot/xifan-downloads/releases/tag/family-v2.2.1)
- **SHA-256**：`BF179764EFFFE69EE9242F0D5C7C62AF958BE961EADDB3ADA4CCB11981A52753`

### 2.2.1 更新亮点
- **修复部分 Win11 网易云音乐等 K 歌不自动切换与不跟唱问题**：新增系统混音器发声检测与音乐窗口歌名识别双重兜底机制，即使播放器未上报系统媒体广播或最小化到托盘，也能稳定换装跟唱（仅匹配音乐播放器，刷网页/看视频绝不误触发）。
- **听歌 K 歌双宠演唱会互动**：电脑听歌时，爸爸与妈妈换上舞台装开唱——每 4 句自动轮流主唱并弹出暖舞台歌词气泡，另一位按屏幕实时方位精准指向主唱打拍；前奏、大间奏与尾奏自动轻摇伴舞。右键「听歌 K 歌」子菜单支持开关、从头对拍及 ±1 秒微调。
- **新版本自动检测与一键静默升级**：右键与系统托盘菜单支持「检查更新」，优先连接官网并自动回退本公开下载仓，支持流式下载、SHA-256 完整性校验与一键静默覆盖重启升级。
- **旧版无损升级**：安装时自动覆盖升级并完整保留 `%APPDATA%` 全部历史配置，无缝继承原位置、尺寸、互动记录、提醒设置与睡眠状态；桌面继续保留「稀饭爸爸」「稀饭妈妈」两个独立图标。

## 系统要求与安装提示

- 仅支持 **Windows 10 / 11（64 位）**，安装不需要管理员权限。
- 日常桌面陪伴不收集任何隐私数据；仅在开启听歌 K 歌时按需获取公开歌词，以及定期/手动查询官方更新清单。
- **Windows 11** 原生自带 WebView2 运行时，开箱即用；部分精简版 **Windows 10** 若未预装 WebView2 Runtime，安装程序会自动检测并引导安装。
- 爸爸支持语音提醒与自定义音量调节，妈妈始终保持静音陪伴。
- 安装包暂未购买代码签名，Windows 可能显示“未知发布者”或 SmartScreen 提示；请先核对上方 SHA-256，再点击“更多信息 → 仍要运行”继续安装。

## 历史版本归档

（已被上方 `2.2.1` 家庭合集版取代，仅供存档参考）

- [稀饭桌宠 2.2.0 家庭合集版](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.2.0/Xifan-FamilyPet-Setup-2.2.0.exe) · [SHA-256 校验](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.2.0/SHA256SUMS-family-2.2.0.txt)
- [稀饭桌宠 2.1.0 家庭合集版](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.1.0/Xifan-FamilyPet-Setup-2.1.0.exe) · [SHA-256 校验](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.1.0/SHA256SUMS-family-2.1.0.txt)
- [稀饭桌宠 2.0.0 家庭合集版](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.0.0/Xifan-FamilyPet-Setup-2.0.0.exe) · [SHA-256 校验](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v2.0.0/SHA256SUMS-family-2.0.0.txt)
- [稀饭桌宠 1.0.0 家庭合集版（Electron）](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v1.0.0/Xifan-FamilyPet-Setup-1.0.0.exe) · [SHA-256 校验](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/family-v1.0.0/SHA256SUMS-family-1.0.0.txt)
- [稀饭爸爸 0.5.0（旧独立版）](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/v0.5.0/Xifan-DadPet-Setup-0.5.0.exe) · [SHA-256 校验](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/v0.5.0/SHA256SUMS-0.5.0.txt)
- [稀饭妈妈 0.2.0（旧独立版）](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/mom-v0.2.0/Xifan-MomPet-Setup-0.2.0.exe) · [SHA-256 校验](https://github.com/chenxuanyo-bot/xifan-downloads/releases/download/mom-v0.2.0/SHA256SUMS-mom-0.2.0.txt)

官网：[https://xifanbaba.com/download/](https://xifanbaba.com/download/)