# 检查配置文件语法
npx hardhat check

# 显示当前配置
npx hardhat config

# 验证配置文件有效性
npx hardhat --verbose config


# 安装以太坊工具箱（推荐）
npm install --save-dev @nomicfoundation/hhardhat-toolbox

# 安装验证插件
npm install --save-dev @nomiclabs/hardhat-etherscan

# 安装 Gas 报告插件
npm install --save-dev hardhat-gas-reporter

# 安装覆盖率插件
npm install --save-dev solidity-coverage

# 创建自定义目录结构
mkdir -p contracts scripts test deployments artifacts

# 清理生成的文件
npx hardhat clean

# 查看项目信息
npx hardhat info