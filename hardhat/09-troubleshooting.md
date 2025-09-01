# 显示详细错误信息
npx hardhat --verbose test
npx hardhat --verbose compile

# 显示堆栈跟踪
npx hardhat test --show-stack-traces
npx hardhat run --show-stack-traces

# 启用调试模式
DEBUG=hardhat* npx hardhat test

# 清理缓存解决编译问题
npx hardhat clean

# 重新安装依赖
rm -rf node_modules package-lock.json
npm install

# 检查版本兼容性
npx hardhat --version
npm list hardhat

# 验证配置文件
npx hardhat check

# 生成错误报告
npx hardhat test --report

# 查看日志文件
tail -f hardhat.log

# 启用性能分析
npx hardhat test --profile