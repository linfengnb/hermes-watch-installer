# Hermes Watch Installer

Windows 工具：把 HermesEnabler 爱马仕表盘一次装到 iPhone 和 Apple Watch，解决 WatchBridge 登录报 503 的问题。

## 支持范围（先核对，不符合不要装）
- Apple Watch：watchOS 27.0–27.3 beta 1（27.3 正式版暂未正式支持，等官方消息）
- iPhone：iOS 17.0–27.3 / 27.4 beta 1
- 电脑：Windows 10/11 x64；macOS 13+（Intel/Apple Silicon 通用版）
- 账号：免费 Apple ID 即可，证书 7 天过期需续签

## 功能和作用
- 修复 WatchBridge 登录 503：苹果改了登录规则，旧工具被拒，本工具按新规则登录
- iPhone 和手表一起装：手表端不再报「无法验证安全性」
- 自动处理 App Group：Backup MG 备份能正常工作
- 自动配对开启开发者模式：工具自动与手表配对把开关变出来，检测到开启后自动继续
- AI 模式（--agent）：工具逐行输出状态与错误码，AI 助手可全程代跑
- 证书满额提示：换一个没装过东西的 Apple ID 即可

## 下载
最新版 v1.4：
- Windows：https://github.com/linfengnb/hermes-watch-installer/releases/download/v1.4/hermes-watch-installer.zip
- Mac：https://github.com/linfengnb/hermes-watch-installer/releases/download/v1.4/hermes-watch-installer-mac.zip
包里有工具 iloader-cli.exe、中文使用说明和执行指南 PDF。

## 安装步骤

### 第一步 准备
1. 装 iTunes，打开确认能看到手机（需要 Apple Mobile Device Service）
2. 备原版 HermesEnabler.ipa（官方 Release 下载，改过包名的不行）：https://github.com/pookjw/HermesEnabler/releases 。检查 IPA 同时包含 iPhone 宿主 App 和 Watch App，不要用 Source code ZIP 代替
3. iPhone 开开发者模式（设置 → 隐私与安全性 → 开发者模式），按提示重启确认；没有入口先插线连电脑再看
4. 数据线连电脑，手机点「信任」并输锁屏密码，手表解锁贴近手机
5. 手表开发者模式：工具会自动配对把开关变出来，停下来等你开；在手表「设置 → 隐私与安全性 → 开发者模式」开启并重启确认，工具检测到后自动继续

下载后核对文件大小与 Release 页面一致。SmartScreen 提示：核对来源后点「更多信息 → 仍要运行」；不要关闭全部安全防护。没有符合条件的 IPA 或版本不在支持范围时不要强行安装。

### 第二步 运行工具
1. 工具和 IPA 放同一文件夹
2. 文件夹地址栏打 cmd 回车，弹出黑窗口
3. 运行：`iloader-cli.exe HermesEnabler.ipa`（文件名带空格/括号用英文引号包住）。AI 助手代跑时加 `--agent`：`iloader-cli.exe --agent HermesEnabler.ipa`
4. 输 Apple ID 邮箱（可用 --email 预填）
5. 输密码：不显示是正常的；键盘按 Shift 切英文，出现中文候选框就删掉重输
6. 输手机上的 6 位验证码
7. 看到手表 100% 和 DONE 就是装好了

#### Mac

终端 cd 到文件夹 → `xattr -dr com.apple.quarantine ./iloader-cli` → `./iloader-cli HermesEnabler.ipa`，其余步骤相同。

运行状态对照（--agent 模式逐行输出）：
- STATUS: device_found → 已找到手机，等待
- STATUS: watch_pair_confirm → 手表上点「信任」
- STATUS: watch_devmode_required / watch_devmode_waiting → 按提示在手表上开开发者模式开关，工具在等
- STATUS: watch_devmode_on / iphone_devmode_on → 已开好，自动继续
- STATUS: login_prompt_email → 输入邮箱
- STATUS: login_prompt_password → 输入密码
- STATUS: login_prompt_2fa → 输入验证码
- STATUS: signed_in / registering_device / certificate / signing / installing_phone / installing_watch → 正在进行，不要中断不要拔线
- PROGRESS: watch 数字 → 手表进度，等到 100
- RESULT: DONE → 成功
- RESULT: FAILED 代码 → 按下面错误对照处理

### 第三步 装好后
1. 手机打开 HermesEnabler，打不开去「设置 → 通用 → VPN 与设备管理」点信任
2. 先点 Backup MG，只点一次，失败就停（重复点会覆盖原始备份；MG 备份不等于健康数据备份）
3. 开爱马仕开关，点 Restart Carousel
4. 手表长按表盘选爱马仕；没出现就重启手表再看
5. 不要随意开启其他系统能力或地区修改选项

## 错误对照
- ERROR: CERT_LIMIT_7460 → 证书满额，换一个没装过东西的 Apple ID 重跑。撤销旧证书会影响其签名 App，撤销前须确认
- ERROR: NO_DEVICE → 拔线重插点信任，iTunes 确认能看到手机，查 Apple Mobile Device Service，再重跑
- ERROR: IPA_NOT_FOUND → 文件名不对，看实际文件名，带空格/括号加引号
- ERROR: IPA_INVALID → 换官方原版 IPA
- ERROR: LOGIN_FAILED → 核对邮箱密码本人输入；查网络，可开 VPN 全局；验证码看可信设备提示
- ERROR: INSTALL_FAILED → 看窗口最后一屏；区分手机/手表哪端失败，手表失败查开发者模式、解锁贴近、IPA 是否含 Watch App
- ERROR: DEVMODE_TIMEOUT → 开发者模式没开好，按提示在手表/手机上开启后重跑
- 表盘未出现 → 核对支持范围、Backup MG 成功、开关、Restart Carousel；重启手表。不要重复点 Backup MG

同一错误最多重试 2 次。设备重置、卸载 App、撤销证书、恢复备份、更换 Apple ID 等影响数据的操作，先确认再做。密码与验证码始终本人输入，不记录不外传。删 App 前必须先恢复 MobileGestalt 备份。无法验证的步骤明确说明，不能假装成功。

## 续签（每 7 天）
免费证书 7 天过期。重跑第二步命令（同一 Apple ID）即续好，不要再点 Backup MG。建议到期前一天续签。

## 验收清单
□ 1. 软件及 IPA 已下载并验证　□ 2. iPhone 正常连接电脑　□ 3. iPhone 开发者模式已开　□ 4. 手表开发者模式已开且配对正常　□ 5. 登录签名成功　□ 6. iPhone 已装 HermesEnabler 并能打开　□ 7. 手表端 100% 且 DONE　□ 8. Backup MG 成功且只执行一次　□ 9. 爱马仕表盘已出现并能正常使用

## 让 AI 助手帮你装（豆包等）
把下面这段话复制发给你的 AI 助手，助手会照本页步骤全程代跑，你只做：插线点信任、手表点配对确认、开开发者模式开关、输密码验证码、最后选表盘。

> 打开这个链接，照里面的步骤帮我装爱马仕表盘，全程你操作电脑，只在输密码和验证码时找我：https://github.com/linfengnb/hermes-watch-installer

基于开源项目 AndreySemjonov/iloader 修改。
