#####生成测试报告
cucumber提供了丰富多样的测试报告生成机制  
cucumber -f 参数可用格式：html、json、junit等
cucumber -o 参数可以指定输出文件路径
命令参数详情参考cucumber --help
例如：cucumber -p iphone6p-9_0 -f pretty -f json -o iphone6-8_4.json