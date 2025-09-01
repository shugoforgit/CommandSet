# 验证已部署的合约
npx hardhat verify --network sepolia DEPLOYED_CONTRACT_ADDRESS

# 带构造函数参数验证
npx hardhat verify --network sepolia DEPLOYED_ADDRESS "arg1" "arg2"

# 验证代理合约
npx hardhat verify --network sepolia DEPLOYED_ADDRESS --contract contracts/MyContract.sol:MyContract

# 设置 Etherscan API 密钥
export ETHERSCAN_API_KEY=your_api_key_here

# 使用配置文件中的密钥
# 在 hardhat.config.js 中配置 etherscan: { apiKey: "..." }

# 验证时显示详细信息
npx hardhat verify --verbose --network sepolia DEPLOYED_ADDRESS


# 验证时指定编译器版本
npx hardhat verify --compiler-version 0.8.19 --network sepolia DEPLOYED_ADDRESS

# 验证优化设置
npx hardhat verify --optimizer-runs 200 --network sepolia DEPLOYED_ADDRESS

# 强制重新验证
npx hardhat verify --force --network sepolia DEPLOYED_ADDRESS

# 检查验证状态
npx hardhat verify --check-status GUID

# 列出所有验证任务
npx hardhat verify --list

# 查看验证详情
npx hardhat verify --show DEPLOYED_ADDRESS