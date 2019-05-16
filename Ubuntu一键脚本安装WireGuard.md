Ubuntu的wireguard一键脚本来了，比CentOS版简单，安装快捷，不需要升级内核。
1、适用于ubuntu版本>=14.04。
2、目前在搬瓦工/vultr的14.04/16.04/18.04版本测试通过。
3、如遇到其他错误请留言，或TG：https://t.me/atrandys

服务端搭建
wget https://raw.githubusercontent.com/atrandys/wireguard/master/wireguard_install_ubuntu.sh && chmod +x wireguard_install_ubuntu.sh && ./wireguard_install_ubuntu.sh

选择1 安装wireguard

等待安装完成，手机可直接扫描，电脑请下载/etc/wireguard/client.conf文件到电脑。
