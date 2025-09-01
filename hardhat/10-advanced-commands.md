# 并行运行测试
npx hardhat test --parallel

# 禁用缓存加速测试
npx hardhat test --no-cache

# 内存优化模式
npx hardhat --max-memory 4096 test

# 运行 Gas 报告
npx hardhat test --gas

# 生成覆盖率报告
npx hardhat coverage

# 使用类型链
npx hardhat compile --typechain

# 使用自定义配置文件
npx hardhat --config custom.config.js test

# 环境变量覆盖配置
export HARDHAT_NETWORK=sepolia
npx hardhat test

# 命令行参数覆盖
npx hardhat test --network localhost --verbose

# 监控 Gas 消耗
npx hardhat test --gas-monitor

# 性能分析
npx hardhat test --profile

# 生成测试报告
npx hardhat test --report output.html