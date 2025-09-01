# 创建新项目目录
mkdir my-hardhat-project
cd my-hardhat-project

# 初始化 npm 项目
npm init -y

# 安装 Hardhat
npm install --save-dev hardhat

# 初始化 Hardhat 项目（选择空配置）
npx hardhat init

# 或使用 TypeScript 模板
npx hardhat init --typescript


# 安装以太坊开发工具包
npm install --save-dev @nomicfoundation/hardhat-toolbox

# 安装以太坊库
npm install ethers

# 安装测试相关
npm install --save-dev @nomicfoundation/hardhat-chai-matchers
npm install --save-dev chai


my-hardhat-project/
├── contracts/           # Solidity 合约目录
├── scripts/            # 部署脚本目录
├── test/              # 测试文件目录
├── hardhat.config.js   # 配置文件
└── package.json