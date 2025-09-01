# 编译所有合约
npx hardhat compile

# 强制重新编译（忽略缓存）
npx hardhat compile --force

# 显示详细编译信息
npx hardhat compile --verbose

# 只编译特定合约
npx hardhat compile contracts/MyContract.sol

# 生成编译报告
npx hardhat compile --report

# 显示字节码大小
npx hardhat compile --size

# 生成类型链类型定义
npx hardhat compile --typechain

# 清理 artifacts 和 cache
npx hardhat clean

# 只清理缓存
npx hardhat clean --cache

# 只清理 artifacts
npx hardhat clean --artifacts

# 查看已编译合约列表
npx hardhat compile --list

# 查看特定合约的编译详情
npx hardhat compile --show MyContract