# macOS VPN Session Guard

## 0.5.5 · Build 35 原生验证向导

在已部署原生控制器的 Mac 上，用验证向导开始和结束临时 VPN 保护会话。点击「开始保护」后，穿梭动画会伴随验证过程。控制器核验通过后，Claude 和 OpenBot 分别亮绿灯，由用户点选打开。窗口底部的列车自动沿高架行驶。

[下载 Build 35 原生升级包与界面源码](https://github.com/Peter-wong78/Easy-way-to-aviod-be-blocked-from-claude/releases/tag/v0.5.5-build35) · [观看约 11 秒的窗口实录](https://github.com/Peter-wong78/Easy-way-to-aviod-be-blocked-from-claude/releases/download/v0.5.5-build35/VerifyWizard-Build35-demo.mp4)

![Build 35 验证向导的双绿灯和高架列车](verify-wizard-build35.jpg)

截图和实录使用测试窗口演示核验成功后的界面。实际会话的两盏灯以本机控制器当次核验的结果为准。

**已有原生向导的用户**可按发布页核对支持的旧版本，先保存工作、结束保护并还原网络，再退出旧面板。升级工具会检查旧版签名，并从原先的应用包读取匹配的控制器资源。具体安装、核验和回退步骤见升级包内的说明。

**使用 0.1.0 命令行版或首次安装的用户**请看下方独立候选版。它使用另一套控制器，目前没有从该版本直接升级到 Build 35 的安装程序。

## 0.1.0 · LetsVPN 安装候选版

[查看预发布和下载附件](https://github.com/Peter-wong78/Easy-way-to-aviod-be-blocked-from-claude/releases/tag/v0.1.0-letsvpn) · 含 macOS 安装包、完整源码、使用说明及 SHA-256 校验值。

- **适用环境**：Apple 芯片、macOS 27.2（26B118）、LetsVPN、活动的 `en0` 单 IPv4、默认且停用的 PF，以及 Apple Command Line Tools 和管理员账号。
- **验证进度**：安装包未签名、未公证。已解包核对，源码 ZIP 解压后 59 项离线测试通过。独立 Mac 的实装、断线和恢复仍待验收。
- **使用方式**：在独立测试机预检并完成两轮本机试验。会话限制整机出站，其他应用也可能断网。保存并退出相关任务后，用随包的离线恢复入口撤回规则。
- **适配其他 VPN**：目前未验证。可编辑预发布源码 ZIP 内的 `vpn_profile.py`，重新打包并验证目标机器。

## 离线源码预览

> Source preview · Offline examples for a temporary macOS VPN session guard. Run the examples with Python 3.9+ and no administrator privileges.

临时会话保护用于降低 VPN 断线后流量回落到物理网卡的风险。现有原型用 macOS 的 PF 防火墙限制整机出站流量，并在工作应用退出后恢复原规则。此仓库提供经过脱敏的规则生成器、恢复判断示例和原型操作说明。运行示例只会输出预览结果。

## 现有面板的操作流程

以下操作适用于已经部署并完成本机验收的「Claude 会话」面板。该面板和管理员安装程序属于本机原型。

1. **开始**。连接本机配置的 VPN，打开会话面板，点击「开始保护」。在 macOS 系统窗口完成管理员授权，等面板显示「保护已核验」，再开始工作。
2. **工作中**。保持 VPN 连通。如果 VPN 断线或线路切换，暂停新的联网请求，先保存手头工作。会话设计为保留 PF 限制，直到用户主动结束。
3. **结束**。等任务结束并保存，用 `⌘Q` 退出工作应用和相关任务，再点击「结束工作并恢复网络」。等面板显示「未开始保护」，确认本轮已结束。
4. **断线后重开**。先走完退出和恢复流程，再重新连接 VPN，开启新会话并核验。面板无法完成恢复时，待相关任务退出后使用该机器上已验收的本地恢复入口，并以规则读回结果为准。

## 下载后怎样离线验证

需要 Python 3.9 或更新版本。进入仓库目录，运行：

```sh
python3 guard_preview.py rules examples/rules.json
python3 guard_preview.py recovery-check examples/recovery.json
python3 -m unittest discover -s tests -v
```

- `rules` 打印示例会话的 PF 锚点规则。示例只接受文档专用地址。规则先放行回环和指定隧道，为指定物理接口上的 VPN 对端 TCP 443 保留例外，最后丢弃其余流量。物理接口例外对整机进程生效。 [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737.html)
- `recovery-check` 用合成快照检查任务退出状态、主规则和其他锚点是否仍与会话记录一致。示例返回 `check_ownership_before_recovery`。把 `tasks_exited` 改成 `false` 或给 `current.nat` 加一行会得到 `hold`。
- 单元测试检查规则顺序、输入校验、退出前拒绝恢复、外部规则变动以及恢复中断后的状态。示例仅用于阅读和核对，实际装载需要完整的本机验收和恢复程序。

## 原型怎样开始和恢复

原型只在预先验收的 PF 基线、应用版本和 VPN 通路满足条件时开始。管理员控制器先保存原规则和本会话的 PF 启用引用，再装载会话规则并读回核对。结束时先检查应用和相关任务是否退出，再核对主规则、会话锚点和系统规则。恢复只撤回本会话的变更并释放自己的启用引用，最后重新读回状态。遇到其他程序更改规则时，流程停下交由用户核对。

## 验证范围

| 对象 | 已有证据 |
| --- | --- |
| 本机旧版原型 | 目前只在一台 Mac 上使用 LetsVPN 实测过手动开始、断线和手动恢复。 |
| 离线源码预览 | 规则生成和恢复判断使用合成输入验证，无需联网或管理员权限。 |
| 自动收尾 | OpenBot 窗口识别和自动收尾仍属实验，日常流程使用手动退出。 |
| 待验证环境 | 其他 Mac、VPN 客户端或版本、睡眠唤醒、换网和升级后的行为需要单独验收。 |

原型的 PF 限制作用于整机，断线时可能同时影响其他应用。开始时的出口核验对应当次受控请求。此预览的范围是本机网络保护与恢复流程。
