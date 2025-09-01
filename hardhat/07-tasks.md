# 显示所有可用任务
npx hardhat help

# 显示特定任务帮助
npx hardhat help test
npx hardhat help compile

# 运行内置任务
npx hardhat accounts
npx hardhat node

# 运行自定义任务
npx hardhat my-task

# 带参数的任务
npx hardhat balance --address 0x123...
npx hardhat deploy --name MyContract --network sepolia

# 任务链式调用
npx hardhat compile && npx hardhat test

// hardhat.config.js
task("accounts", "Prints the list of accounts", async (taskArgs, hre) => {
  const accounts = await hre.ethers.getSigners();
  accounts.forEach((account) => console.log(account.address));
});

task("balance", "Prints an account's balance")
  .addParam("account", "The account's address")
  .setAction(async (taskArgs) => {
    const balance = await ethers.provider.getBalance(taskArgs.account);
    console.log(ethers.utils.formatEther(balance), "ETH");
  });