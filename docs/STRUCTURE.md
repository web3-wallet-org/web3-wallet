# 项目目录结构说明

> [!NOTE]
> 本文记录早期的完整系统目录设想。当前仓库已经定位为 Web3 Wallet Labs，只有实际存在的实验代码属于维护范围；文中“待实现”目录不是默认开发计划。

## 📁 完整目录树

```
web3-wallet-labs/
├── cmd/                          # 可执行程序入口
│   ├── server/                   # API 服务器
│   │   └── main.go              # HTTP API 服务
│   ├── worker/                   # 后台任务
│   │   └── main.go              # 扫块、归集等后台任务
│   └── cli/                      # 命令行工具
│       └── main.go              # Gas 估算等 CLI 工具
│
├── internal/                     # 私有应用代码（不对外暴露）
│   ├── scanner/                  # 扫块模块 ✅ 已实现
│   │   ├── scanner.go           # 扫块核心逻辑
│   │   └── deposit_handler.go   # 充值处理器
│   │
│   ├── transfer/                 # 转账模块 ✅ 已实现
│   │   └── transfer.go          # 转账逻辑
│   │
│   ├── risk/                     # 风控模块 ✅ 已实现
│   │   └── checker.go           # 风控检查器
│   │
│   ├── collect/                  # 归集模块 🚧 待实现
│   │   ├── collector.go         # 归集策略
│   │   ├── scheduler.go         # 定时调度
│   │   └── rules.go             # 归集规则
│   │
│   ├── deposit/                  # 入账模块 🚧 待实现
│   │   ├── detector.go          # 充值检测
│   │   ├── confirm.go           # 确认机制
│   │   └── notify.go            # 入账通知
│   │
│   ├── wallet/                   # 钱包管理 🚧 待实现
│   │   ├── manager.go           # 钱包管理器
│   │   ├── keystore.go          # 密钥存储
│   │   └── address.go           # 地址生成
│   │
│   ├── repository/               # 数据访问层 🚧 待实现
│   │   ├── transaction.go       # 交易记录
│   │   ├── address.go           # 地址管理
│   │   └── balance.go           # 余额管理
│   │
│   └── service/                  # 业务服务层 🚧 待实现
│       ├── wallet_service.go
│       ├── transaction_service.go
│       └── chain_service.go
│
├── pkg/                          # 公共库（可复用、可导出）
│   ├── gas/                      # Gas 估算 ✅ 已实现
│   │   ├── suggest.go           # Gas 参数估算
│   │   └── example_test.go      # 使用示例
│   │
│   ├── chain/                    # 链客户端封装 🚧 待实现
│   │   ├── client.go            # 统一客户端接口
│   │   ├── ethereum.go          # 以太坊实现
│   │   ├── bsc.go               # BSC 实现
│   │   └── polygon.go           # Polygon 实现
│   │
│   ├── signer/                   # 签名工具 🚧 待实现
│   │   ├── signer.go
│   │   └── local.go             # 本地签名
│   │
│   ├── crypto/                   # 加密工具 🚧 待实现
│   │   ├── aes.go
│   │   └── kms.go               # KMS 集成
│   │
│   └── utils/                    # 通用工具 🚧 待实现
│       ├── bigint.go            # 大数处理
│       ├── retry.go             # 重试逻辑
│       └── logger.go            # 日志工具
│
├── api/                          # API 定义
│   └── http/                     # HTTP API ✅ 已实现
│       ├── handler/
│       │   └── handler.go       # API 处理器
│       └── middleware/          # 中间件 🚧 待实现
│           ├── auth.go
│           └── ratelimit.go
│
├── config/                       # 配置文件 ✅ 已实现
│   ├── config.go                # 配置结构体
│   └── config.yaml              # 默认配置
│
├── docs/                         # 文档 ✅ 已实现
│   ├── ARCHITECTURE.md          # 系统架构
│   └── STRUCTURE.md             # 目录结构（本文件）
│
├── migrations/                   # 数据库迁移 🚧 待实现
│   ├── 001_init.sql
│   └── 002_add_risk_table.sql
│
├── scripts/                      # 脚本工具 🚧 待实现
│   ├── deploy.sh
│   └── backup.sh
│
├── test/                         # 集成测试 🚧 待实现
│   └── integration/
│
├── .gitignore                   # Git 忽略配置 ✅
├── go.mod                       # Go 模块文件 ✅
├── go.sum                       # Go 依赖锁定
├── Makefile                     # 构建脚本 ✅
└── README.md                    # 项目说明 ✅
```

## 📦 目录职责说明

### cmd/ - 可执行程序

每个子目录对应一个可执行程序：

- **server**: HTTP API 服务，对外提供钱包接口
- **worker**: 后台任务，运行扫块、归集等长期任务
- **cli**: 命令行工具，用于测试和调试

### internal/ - 私有业务逻辑

**为什么叫 internal？**
Go 的 `internal` 目录有特殊含义：只能被同一模块内的代码导入，不能被外部导入。这保证了业务逻辑的封装性。

核心模块：
- **scanner**: 扫描区块链，检测交易
- **transfer**: 发送交易到链上
- **collect**: 自动归集资金
- **deposit**: 处理用户充值
- **risk**: 风险控制和审批
- **wallet**: 钱包和密钥管理
- **repository**: 数据库访问层
- **service**: 业务服务层

### pkg/ - 公共库

**可复用的工具库**，其他项目也可以导入使用：

- **gas**: Gas 费用估算（已完成）
- **chain**: 多链客户端封装
- **signer**: 交易签名
- **crypto**: 加密解密
- **utils**: 通用工具函数

### api/ - API 层

对外接口定义：
- **http**: RESTful API
- **grpc**: gRPC API（可选）

### config/ - 配置管理

- `config.go`: 配置结构体定义
- `config.yaml`: 默认配置文件
- 支持环境变量覆盖

## 🚀 快速开始

### 1. 初始化项目

```bash
cd /home/andy/andy/wallet
go mod download
```

### 2. 运行 CLI 工具（Gas 估算）

```bash
go run cmd/cli/main.go
```

### 3. 启动 API 服务器

```bash
go run cmd/server/main.go
```

访问: http://localhost:8080/health

### 4. 启动后台 Worker（扫块）

```bash
# 先配置 config.yaml 中的链 RPC
go run cmd/worker/main.go
```

## 📝 开发规范

### 代码组织

```
feature/
├── handler.go      # 核心逻辑
├── handler_test.go # 单元测试
├── types.go        # 类型定义
└── utils.go        # 辅助函数
```

### 命名规范

- **文件名**: 小写 + 下划线，如 `deposit_handler.go`
- **包名**: 小写单数，如 `package scanner`
- **接口名**: 名词，如 `Handler`, `Repository`
- **函数名**: 动词开头，如 `HandleBlock()`, `GetBalance()`

### 导入规范

```go
import (
    // 标准库
    "context"
    "fmt"

    // 第三方库
    "github.com/ethereum/go-ethereum/common"

    // 本项目
    "github.com/web3-wallet-org/web3-wallet-labs/pkg/gas"
    "github.com/web3-wallet-org/web3-wallet-labs/internal/scanner"
)
```

## 🔧 常用命令

```bash
# 运行测试
make test

# 格式化代码
make fmt

# 编译所有程序
make build

# 运行 Gas 估算示例
make run-gas

# 运行 API 服务器
make run-server

# 运行 Worker
make run-worker
```

## 📚 相关文档

- [系统架构](./ARCHITECTURE.md)
- [API 文档](./API.md) (待创建)
- [部署指南](./DEPLOY.md) (待创建)

## ✅ 已实现功能

- [x] 项目结构搭建
- [x] Gas 估算模块
- [x] 扫块模块
- [x] 转账模块
- [x] 风控模块
- [x] 配置管理
- [x] HTTP API 框架

## 🚧 待实现功能

- [ ] 归集模块
- [ ] 入账确认
- [ ] 钱包管理
- [ ] 数据库集成
- [ ] 完整的 API 实现
- [ ] 代币支持（ERC20/BEP20）
- [ ] 监控告警
- [ ] 部署脚本
