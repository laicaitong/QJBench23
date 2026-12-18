# QJ Bench 23 · 钱江 23 款赛 600 仪表试播

基于 [CarWithin 1.2.0](https://github.com/xmz28/CarWithin/tree/9804af09a3f9492aaf2f56a34fdd76389f7b07d7) 的独立 iOS 实验版，修改于 2026 年 12 月 18 日。新增「钱江 23 款赛 600（直传实验）」预设、两个帧率档位和两段本地测试片。支持与原版区分的 App 名称和标识。

## 停车试播

1. 停止其他投屏，仪表进入「手机互联」。iPhone 连接本车仪表 Wi-Fi，允许本地网络访问。试播目标为 192.168.0.1，手机需在同一 192.168.0.x 网段。
2. 选择「本机 CarPlay」模式，进入「设置 → 当前输出 → 钱江 → 钱江 23 款赛 600（直传实验）」。无需启动 CarPlay。
3. 在「输出设置」选择「30 FPS 优先直传」，分别点「试播 Baseline」和「试播 High」。每段最长 30 秒，切入后台会停止。查看仪表边框是否完整、计数是否在 0 到 89 之间循环，以及日志中「首帧已发送」的输出方式。
4. 停止试播，改用「25 FPS 兼容转码」对照。同一份 800×362 测试片在两个档位均可使用。仪表上报的原始帧率为 0，30 FPS 仅为目标值。实际帧率受仪表拉帧速度等因素影响。

本地试播可验证仪表能否接收和显示视频，无法验证真实导航、锁屏和相机切换。工程不含 MFi 配件身份、Apple 签名或个人诊断日志。实际 CarPlay 连接仍需要有效的授权配件身份。请勿提交任何证书、密钥或设备标识。

## 构建与许可

[源代码及样片](./QJBench23-iOS-25-30.zip) 中包含 Xcode 工程、测试脚本及说明。解压后用 Xcode 打开 TDSCarKit.xcodeproj。组合程序按 [AGPL-3.0-only](./LICENSE) 分发。原作者及组件的许可和声明保留在源码包的 LICENSE、LICENSES、THIRD_PARTY_NOTICES.txt 等文件中。

[GitHub Actions](https://github.com/laicaitong/QJBench23/actions) 使用公开仓库的标准 macOS 运行器。成功的构建提供 QJBench23-iOS-unsigned 压缩包，包含需自行签名的 iPhone IPA 和 SHA256.txt。此项目没有与 Apple 或摩托车制造商的官方关联。
