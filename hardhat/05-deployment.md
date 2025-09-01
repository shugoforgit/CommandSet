# 运行部署脚本
npx hardhat run scripts/deploy.js

# 在特定网络部署
npx hardhat run scripts/deploy.js --network sepolia

# 使用特定账户部署
npx hardhat run scripts/deploy.js --account 1

// scripts/deploy.js
async function main() {
  const [deployer] = await ethers.getSigners();
  console.log("Deploying with account:", deployer.address);

  const MyContract = await ethers.getContractFactory("MyContract");
  const myContract = await MyContract.deploy("Constructor Argument");
  
  await myContract.deployed();
  console.log("Contract deployed to:", myContract.address);
}

main().catch((error) => {
  console.error(error);
  process.exit(1);
});

# 显示估算的 Gas 费用
npx hardhat run scripts/deploy.js --estimate-gas

# 显示部署详情
npx hardhat run scripts/deploy.js --verbose

# 模拟部署（不实际发送交易）
npx hardhat run scripts/deploy.js --dry-run

# 运行多个部署脚本
npx hardhat run scripts/deploy-*.js

# 按顺序运行部署
npx hardhat run scripts/deploy1.js && npx hardhat run scripts/deploy2.js

# 使用部署标签
npx hardhat deploy --tags mainnet