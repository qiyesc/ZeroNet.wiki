以Debian系统举例，其他系统可以用类似思路来安装。
1. 通过putty等工具以root用户进入vps
2. 命令行输入 `apt-get update`
3. 命令行输入 `apt-get install tmux` (安装tmux)
4. 命令行输入 `tmux new -s zeronet` （开启新的tmux会话，在会话中执行下面的命令）
5. 命令行输入 `apt-get install msgpack-python python-gevent` （安装zeronet所需插件）
6. 命令行输入 `wget https://github.com/HelloZeroNet/ZeroNet/archive/master.tar.gz` （下载最新的zeronet包）
7. 命令行输入 `tar xvpfz master.tar.gz` （解压）
8. 命令行输入 `cd ZeroNet-master/plugins` （定位到zeronet的插件文件夹）
9. 命令行输入 `mv disabled-Bootstrapper Bootstrapper` （开启zero协议的tracker功能-可选）
10. 命令行输入 `mv disabled-UiPassword UiPassword` （开启密码保护功能）
11. 命令行输入 `cd ..` （返回上一层文件夹）
12. 命令行输入 `vi zeronet.conf` （创建并编辑配置文件）
13. 文件内容写入(注意空格)（按下键盘`i`键进入编辑模式，在编辑模式中输入下面内容）
```
[global]
ui_ip = 0.0.0.0
ui_port = 8888
ui_password = woshimima
```
(随你喜欢改变端口号或密码)

14. 保存zeronet.conf并退出（按下`Esc`键退出编辑模式，输入`:wq`实现保存并退出）
15. 命令行输入 `python2 zeronet.py` 开启zeronet
16. 在电脑或手机的浏览器中打开 `http://你VPS的公网IP:8888` ，进入密码页面，输入`woshimima`后正式进入。

（如果是ipv6地址，请用 `http://[你VPS的公网IP]:8888` 格式）

17. 关闭你的putty等ssh软件就行啦。
