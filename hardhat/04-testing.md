# 运行所有测试
npx hardhat test

# 运行特定测试文件
npx hardhat test test/MyContract.test.js

# 运行目录下所有测试
npx hardhat test test/

# 使用通配符运行测试
npx hardhat test test/**/*.test.js


# 运行包含特定字符串的测试
npx hardhat test --grep "should transfer"

# 排除特定测试
npx hardhat test --grep "should transfer" --invert

# 运行特定测试套件
npx hardhat test --grep "MyContract"

# 显示详细测试输出
npx hardhat test --verbose

# 显示测试覆盖率
npx hardhat coverage

# 生成 Gas 消耗报告
npx hardhat test --gas

# 并行运行测试
npx hardhat test --parallel

# 在第一个失败时停止
npx hardhat test --bail

# 设置超时时间（毫秒）
npx hardhat test --timeout 60000

# 显示堆栈跟踪
npx hardhat test --show-stack-traces

# 启用 console.log
npx hardhat test --log

# 在特定网络运行测试
npx hardhat test --network localhost

# 在测试网运行测试
npx hardhat test --network sepolia

# 使用默认账户运行测试
npx hardhat test --account 0