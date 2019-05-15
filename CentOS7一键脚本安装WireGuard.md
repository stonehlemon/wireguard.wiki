Welcome to the wireguard wiki!
1、VPS应安装为centos7系统，使用xshell或其他ssh工具连接VPS后，执行下面命令：
yum install -y wget && wget https://raw.githubusercontent.com/atrandys/wireguard/master/wireguard_install.sh && chmod +x wireguard_install.sh && ./wireguard_install.sh

2、执行脚本会弹出选择项，首先我们选择安装内核，安装过程中需要几分钟，最后按照提示重启。

3、重启完毕，使用xshell连接VPS，执行下面命令：
./wireguard_install.sh


