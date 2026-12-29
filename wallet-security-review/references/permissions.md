# D 外部请求与授权

追到实际执行授权检查的钱包服务或合约。

- **D1** 按 approve、[ERC-2612 Permit](https://eips.ethereum.org/EIPS/eip-2612)、Permit2 或 NFT 授权语义核对资产、所有者、spender 或 operator、额度与期限。区分签名截止时间和授权有效期。
- **D2** 连接账户不授予签名权。核实逐次确认或已有授权的链、目标、方法、预算、期限和撤销状态，包括会话密钥。
- **D3** 核对 Provider 暴露的方法和字段，内部管理、密钥与调试接口在后台也应受限。
- **D4** 从可信宿主取得 origin，核对协议、主机、端口和子域边界，勿信任请求自报的站点。
- **D5** 核实 RPC 方法、参数结构以及 ENS 等解析结果与最终地址的绑定。
- **D6** 对照确认摘要与最终 calldata，逐项核实批量调用的目标、顺序、参数和转移值。区分模拟预测与实际授权。
- **D7** 检查路由与恢复入口的权限。拒绝、锁定或换账户后，旧请求应失效或重新确认。
- **D8** WalletConnect 与深链核对会话、链、账户、方法、回调和请求 ID，检查断连与并发响应归属。
- **D9** 多签或 MPC 参与者应确认同一提案，核实参与者身份、会话与提案变更处理。
- **D10** 无限额度、整组 NFT 授权是否明确且符合用户选择？
- **D11** 检查 [WebView](https://developer.android.com/privacy-and-security/risks/insecure-webview-native-bridges)、扩展消息和 [Electron IPC](https://www.electronjs.org/docs/latest/tutorial/security#17-validate-the-sender-of-all-ipc-messages) 的发送方、frame 和导航后权限，来源不明时核实隔离措施。
- **D12** 对照可信配置核实执行层的成员、签名去重、阈值与变更权限。
