seckill/
├── cmd/                              # 应用入口
│   ├── api/
│   │   └── main.go                   # HTTP/gRPC 服务入口
│   └── consumer/
│       └── main.go                   # MQ 消费者入口
├── internal/                         # 内部包（核心业务）
│   ├── domain/                       # 领域层
│   │   ├── entity/                   # 实体
│   │   │   ├── product.go
│   │   │   ├── seckill.go
│   │   │   └── order.go
│   │   ├── valueobject/              # 值对象
│   │   │   ├── money.go
│   │   │   └── order_status.go
│   │   ├── repository/               # 仓储接口
│   │   │   ├── product_repo.go
│   │   │   ├── seckill_repo.go
│   │   │   └── order_repo.go
│   │   ├── service/                  # 领域服务
│   │   │   └── stock_service.go
│   │   └── event/                    # 领域事件
│   │       └── order_event.go
│   ├── application/                  # 应用层
│   │   ├── service/
│   │   │   ├── seckill_service.go
│   │   │   └── order_service.go
│   │   ├── dto/                      # 数据传输对象
│   │   │   ├── seckill_dto.go
│   │   │   └── order_dto.go
│   │   └── assembler/                # DTO转换器
│   │       └── order_assembler.go
│   ├── infrastructure/               # 基础设施层
│   │   ├── persistence/              # 持久化实现
│   │   │   ├── mysql/
│   │   │   │   ├── product_repo_impl.go
│   │   │   │   ├── seckill_repo_impl.go
│   │   │   │   └── order_repo_impl.go
│   │   │   └── model/                # 数据库模型
│   │   │       ├── product_model.go
│   │   │       ├── seckill_model.go
│   │   │       └── order_model.go
│   │   ├── cache/                    # 缓存实现
│   │   │   ├── redis.go
│   │   │   ├── stock_cache.go        # 库存缓存
│   │   │   └── distributed_lock.go   # 分布式锁
│   │   ├── mq/                       # 消息队列
│   │   │   ├── rabbitmq.go
│   │   │   ├── producer.go
│   │   │   └── consumer.go
│   │   └── config/                   # 配置
│   │       └── config.go
│   └── interfaces/                   # 接口层
│       ├── http/
│       │   ├── handler/
│       │   │   ├── seckill_handler.go
│       │   │   └── order_handler.go
│       │   ├── middleware/
│       │   │   ├── ratelimit.go      # 限流
│       │   │   └── auth.go
│       │   └── router.go
│       └── grpc/
│           ├── seckill_server.go
│           └── proto/
│               └── seckill.proto
├── pkg/                              # 公共包
│   ├── snowflake/                    # 雪花ID
│   │   └── snowflake.go
│   ├── logger/
│   │   └── logger.go
│   └── errors/
│       └── errors.go
├── configs/
│   └── config.yaml
├── go.mod
└── go.sum
