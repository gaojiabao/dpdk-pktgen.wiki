回放数据包test.pcap, 执行命令:

/app/x86_64-native-linuxapp-gcc/pktgen -c 0x0f -n 4 -m 1024 -- -P -T -m "[1:2].0" -s 0:test.pcap

修改数据包开关:（默认配置用于发送单包）

range  pcap mode [0, 1]               - 0:关闭修改数据包 1:开启修改数据包

修改MAC地址:

range 0 src mac mode [0,1,2,3]        - 0:不修改 1:指定MAC 2:递增MAC 3:随机MAC

range 0 dst mac mode [0,1,2,3]

修改IP地址：

range 0 src ip mode [0,1,2,3]         - 0:不修改 1:指定IP 2:递增IP 3:随机IP

range 0 dst ip mode [0,1,2,3]

修改端口号:

range 0 src port mode [0,1,2,3]       - 0:不修改 1:指定Port 2:递增Port 3:随机Port

range 0 dst port mode [0,1,2,3]
