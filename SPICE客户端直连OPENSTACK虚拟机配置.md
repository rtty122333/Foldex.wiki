1.备份/etc/nova/nova.conf

2.编辑/etc/nova/nova.conf：

根据下面表格进行配置：

| 选项  | 值 |
| ------------- | ------------- |
| vnc_enabled  | False  |
| agent_enabled  | True  |
| enabled | True | 
| html5proxy_base_url | http://127.0.0.1:6082/spice_auto.html |
| keymap | en-us |
| server_listen | 127.0.0.1 |
| server_proxyclient_address | 127.0.0.1 |

3.运行虚拟机的server端安装spice服务包：

sudo dnf install -y  spice-server spice-vdagent spice-gtk-tools spice-protocol openstack-nova-spicehtml5proxy.noarch

4.重启nova：

sudo openstack-service restart nova

5.在dashboard上新建一个虚拟机，例如名字为test。

6.查看新建的虚拟机ID：

nova list 找到对应ID

7.找虚拟机对应的spice端口：

ps aux | grep qemu-kvm | grep 虚拟机ID

8.用spice客户端连接虚拟机：

spicy -h HOST主机IP -p 端口号