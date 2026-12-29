# Web3 Wallet

面向 Web3 钱包工程师的一体化仓库（原 `web3-wallet-labs` 与 `web3-wallet-notes` 合并），聚焦两大核心功能：

1. **Web3 钱包代码实验**：用可运行的 Go 代码验证 HD 派生、Gas、交易签名广播、扫块、风控与 DEX Swap 聚合。
2. **Web3 钱包学习笔记**：沉淀原理总结、系统设计、源码分析与面试表达（`docs/` 可直接作为 Obsidian 笔记库打开）。

---

## 目录结构

```text
web3-wallet/
├── cmd/                # 场景入口（CLI / HTTP Server / Worker）
├── internal/           # 核心实现（transfer / scanner / risk 等）
├── pkg/                # 通用工具包（gas 等）
├── api/                # 接口定义（http / swap OpenAPI 契约）
├── config/             # 配置示例
├── playground/         # 独立实验代码（bip39_bip44 / swap 聚合器等）
└── docs/               # 学习笔记库（可直接用 Obsidian 打开）
    ├── README.md       # 笔记总目录
    ├── eth/            # Ethereum 基础、交易机制、钱包工程与密钥管理
    ├── Uniswap/        # Uniswap 原理与 Swap 系统设计
    ├── 精通以太坊/      # 《精通以太坊》章节学习总结
    ├── labs/           # 钱包实验架构与边界文档
    └── inbox/          # 尚未归类的零碎记录
```

---

## 一、核心代码实验

| 实验模块 | 代码入口 | 验证内容 |
| :--- | :--- | :--- |
| BIP39 / BIP44 | `playground/bip39_bip44.go` | 助记词、派生路径、地址与私钥 |
| DEX Swap 聚合 | `playground/swap/`、`api/swap/openapi.yaml` | 0x / 1inch / KyberSwap 报价、授权、交易构造与订单状态 |
| Gas 参数估算 | `pkg/gas/` | Gas Limit、Legacy、EIP-1559 与速度档位 |
| EVM 转账流程 | `internal/transfer/` | 余额、Nonce、交易构造、签名、广播与回执 |
| 区块扫描 | `internal/scanner/` | 按区块扫描与充值地址匹配 |
| 风控规则 | `internal/risk/` | 黑白名单、单笔限额与每日限额 |
| 场景入口 | `cmd/`、`api/http/` | CLI、HTTP 和 Worker 形式的组合验证 |

### 快速运行

```bash
go mod download
go test ./...
```

示例入口：

```bash
go run playground/hello/main.go
go run playground/bip39_bip44.go
go run playground/swap/cmd/swap-api/main.go
go run cmd/cli/main.go
go run cmd/server/main.go
go run cmd/worker/main.go
```

> 部分实验需要可用的 EVM RPC，请先检查 `config/config.yaml`，切勿提交私钥或生产凭据。

---

## 二、学习笔记（`docs/`）

知识沉淀遵循：

```text
零碎记录 (docs/inbox/) -> 主题笔记 -> 系统设计 -> 最小实验 -> 面试表达
```

- 完整笔记导航见 [docs/README.md](docs/README.md)
- 实验架构与设计文档见 [docs/labs/SUMMARY.md](docs/labs/SUMMARY.md)（含 `ARCHITECTURE.md`、`BIP39_BIP44.md`、`STRUCTURE.md`）
- Swap 实验配套架构图与时序图见 [playground/swap/docs/README.md](playground/swap/docs/README.md)

---

## 仓库信息

- GitHub：[`web3-wallet-org/web3-wallet`](https://github.com/web3-wallet-org/web3-wallet)
- Go module：`github.com/web3-wallet-org/web3-wallet`
