# Web3 Wallet Labs 项目上下文

## 项目目标

这是一个用于学习和验证 Web3 钱包技术的 Go 实验仓库，不是生产钱包服务。

系统化知识总结维护在 Web3 Wallet Notes；这里主要保存最小、可运行、可测试的实验代码。

## 当前实验

- `playground/bip39_bip44.go`：助记词、派生路径和地址。
- `pkg/gas/`：Legacy 与 EIP-1559 Gas 参数。
- `internal/transfer/`：EVM 交易构造、签名、广播和回执。
- `internal/scanner/`：区块扫描和目标地址匹配。
- `internal/risk/`：限额和名单规则。
- `cmd/`、`api/`：用于组合验证上述能力的场景入口。

## 修改原则

1. 每次修改只验证一个明确的技术问题或完整流程。
2. 优先补充测试、运行说明、简化假设和生产风险。
3. 不因追求“企业级架构”而主动增加数据库、消息队列、缓存或微服务。
4. `cmd/server` 和 `cmd/worker` 是实验入口，不代表仓库要演进成完整平台。
5. 新实验应链接 Web3 Wallet Notes 中对应的原理文档。
6. 不在代码、配置或文档中保存真实私钥、助记词和生产凭据。

## 常用命令

```bash
go mod download
go test ./...
go run playground/bip39_bip44.go
go run cmd/cli/main.go
```

## 历史文档

`docs/ARCHITECTURE.md`、`docs/STRUCTURE.md` 和 `docs/SUMMARY.md` 包含早期的完整钱包系统推演。可以将其作为学习材料，但其中未实现模块不是当前开发计划。
