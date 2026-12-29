# Wallet Development Skills

面向区块链钱包与 Web3 前端的两套审查工具，可单独使用，也可联合评审。

| 想确认的问题 | 选择的 Skill | 调用示例 |
| --- | --- | --- |
| 资产、密钥和权限是否安全？ | [wallet-security-review](./wallet-security-review/SKILL.md) | `$wallet-security-review 只审暂存区，核对转账金额和签名参数。` |
| 用户能否核对操作、判断结果并从错误中恢复？ | [wallet-ux-review](./wallet-ux-review/SKILL.md) | `$wallet-ux-review 根据这组截图评审转账确认和失败重试流程。` |

两套审查都按实际影响分为 P0、P1、P2，证据不足的事项单列。联合评审时，同一根因只计一次。例如确认金额与签名金额不符，由安全审查记录，体验审查补充用户在哪一步受到误导。

## 安装

```sh
npx skills add satoru-labs/wallet-development-skills
```

## 输出

默认将 Markdown 报告写入受审仓库根目录。只需对话反馈时，在请求中注明「只读，不写文件」。仅提供代码片段或截图时直接在对话中回复。

## License

MIT@vanishcode
