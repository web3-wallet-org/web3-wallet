# Web3 Wallet Labs

用于验证 Web3 钱包技术细节的 Go 实验仓库。

本仓库不是生产钱包服务，也不以实现完整的充值、提现、归集或托管平台为目标。`server`、`worker` 等入口只是为了在接近真实场景的上下文中验证代码。

## 仓库定位

每个实验应围绕一个具体问题展开，例如：

- BIP39 助记词如何生成种子？
- BIP44 派生路径如何影响地址？
- Legacy 与 EIP-1559 交易如何估算 Gas？
- EVM 交易如何构造、签名、广播和查询回执？
- 区块扫描怎样发现目标地址的充值？
- 简单的限额和名单规则如何表达？

系统化知识总结统一维护在 **[Web3 Wallet Notes](https://github.com/web3-wallet-org/web3-wallet-notes)**；本仓库负责提供可运行证据。

## 当前实验

| 实验 | 代码入口 | 验证内容 |
| --- | --- | --- |
| BIP39/BIP44 | `playground/bip39_bip44.go` | 助记词、派生路径、地址和私钥 |
| Gas 参数 | `pkg/gas/` | Gas Limit、Legacy、EIP-1559 和速度档位 |
| EVM 转账 | `internal/transfer/` | 余额、Nonce、交易构造、签名、广播和回执 |
| 区块扫描 | `internal/scanner/` | 按区块扫描和充值地址匹配 |
| 风控规则 | `internal/risk/` | 黑白名单、单笔限额和每日限额 |
| 场景入口 | `cmd/`、`api/` | CLI、HTTP 和 Worker 形式的组合验证 |

## 运行

```bash
go mod download
go test ./...
```

部分实验需要可用的 EVM RPC，请先检查 `config/config.yaml`，不要提交密钥或生产凭据。

示例入口：

```bash
go run playground/hello/main.go
go run playground/bip39_bip44.go
go run cmd/cli/main.go
go run cmd/server/main.go
go run cmd/worker/main.go
```

## 实验规范

新增实验时应包含：

1. 要验证的问题；
2. 最小运行命令；
3. 预期结果和测试；
4. 为简化实验做出的假设；
5. 生产环境仍需解决的风险；
6. 对应的 Web3 Wallet Notes 文档链接。

实验代码不因“架构看起来完整”而添加数据库、队列、缓存或微服务。只有当这些组件本身就是验证对象时才引入。

## 文档说明

- [`docs/BIP39_BIP44.md`](docs/BIP39_BIP44.md)：HD Wallet 实验笔记。
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)：早期的钱包系统架构推演，不代表当前仓库要实现的产品范围。
- [`docs/STRUCTURE.md`](docs/STRUCTURE.md)：早期目录规划，其中标记为待实现的模块不再默认作为开发路线。
- [`docs/SUMMARY.md`](docs/SUMMARY.md)：现有实验清单和边界说明。

## 仓库信息

- GitHub：[`web3-wallet-org/web3-wallet-labs`](https://github.com/web3-wallet-org/web3-wallet-labs)
- Go module：`github.com/web3-wallet-org/web3-wallet-labs`
