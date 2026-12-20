# Hermes Watch Installer

Windows 工具：把 HermesEnabler 爱马仕表盘一次装到 iPhone 和 Apple Watch，解决 WatchBridge 登录报 503 的问题。

## 功能和作用
- 修复 WatchBridge 登录 503：苹果改了登录规则，旧工具的登录身份被拒。本工具按新规则登录，正常输账号密码和验证码即可。
- iPhone 和手表一起装：自动注册 iPhone 与 Apple Watch 两个设备，手表端不再报「无法验证安全性」。
- 自动处理 App Group：手表端的 Backup MG 备份能正常工作。
- 证书满额提示：账号证书满时换一个没装过东西的 Apple ID 即可。

## 给 AI 助手用（豆包等）
把仓库链接和仓库里的《AI-Agent安装执行指南.pdf》发给你的 AI 助手，说「照这份指南帮我装爱马仕表盘」，助手会全程代跑，只在输密码和验证码时找你。工具带 AI 模式（--agent），会把每一步状态报给助手。

## 第一步：准备
1. Windows 10/11 电脑，装好 iTunes（需要 Apple Mobile Device Service；装完打开一次 iTunes，能看到手机就对了）。
2. 原版 HermesEnabler.ipa（不要用改过包名的版本，会被拒绝）。
3. iPhone：设置 → 隐私与安全性 → 开发者模式 打开（可能要重启手机，重启后点「打开」）。
4. Apple Watch：设置 → 隐私与安全性 → 开发者模式 打开。
5. iPhone 用数据线连电脑，手机弹窗点「信任」；手表解锁并贴近手机。

## 第二步：安装
1. 把 iloader-cli.exe 和 HermesEnabler.ipa 放进同一个文件夹（比如桌面新建一个文件夹）。
2. 打开这个文件夹，点一下最上面的地址栏，把里面的文字删掉，输入 cmd，按回车，会弹出一个黑窗口。
3. 在黑窗口输入下面这行，按回车：iloader-cli.exe HermesEnabler.ipa
   如果你的 IPA 文件名带空格或括号（比如 HermesEnabler (2).ipa），要带英文引号：iloader-cli.exe "HermesEnabler (2).ipa"
4. 输入 Apple ID 邮箱，按回车。
5. 输入密码。注意：密码输入时屏幕上什么都不显示，这是正常的，输完直接按回车；键盘先按 Shift 切成英文，如果出现中文候选框说明还是中文输入法，删掉重输。
6. 把手机上弹出的 6 位验证码输进黑窗口，按回车。
7. 如果出现错误 7460（证书满额）：关掉黑窗口，重复第 2–6 步，邮箱换一个没装过东西的 Apple ID。
8. 看到手表端 100% 和最后的 DONE，就是装好了。如果报错找不到手机：拔下数据线重插，手机点「信任」，在 iTunes 里确认能看到手机，再重复第 3 步。

## 第三步：装好后
1. iPhone 打开 HermesEnabler。打不开就去 设置 → 通用 → VPN 与设备管理，点开发者账号，点「信任」。
2. 先点 Backup MG 备份。只能点这一次！备份失败就停下来，不要乱点开关。
3. 打开爱马仕表盘开关，点 Restart Carousel。
4. 抬手看手表，长按表盘，选爱马仕表盘。

## 注意
- 免费证书 7 天过期，重复第二步续签（同一 Apple ID），千万不要再点 Backup MG。
- 删 App 前必须先在 HermesEnabler 里恢复 MobileGestalt 备份。
- 支持：Apple Watch watchOS 27.0–27.3 beta 1；iPhone iOS 17.0–27.3 / 27.4 beta 1。
- 基于开源项目 AndreySemjonov/iloader 修改。
