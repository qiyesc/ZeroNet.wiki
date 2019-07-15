Welcome to the ZeroNet wiki!
以Debian的系统举例，其他系统可以用类似思路来安装。

通过油灰等工具以根用户进入VPS

命令行输入 apt-get update

命令行输入apt-get install tmux（安装TMUX）

命令行输入tmux new -s zeronet（开启新的TMUX会话，在会话中执行下面的命令）

命令行输入apt-get install msgpack-python python-gevent（安装zeronet所需插件）

命令行输入wget https://github.com/HelloZeroNet/ZeroNet/archive/master.tar.gz（下载最新的zeronet包）

命令行输入tar xvpfz master.tar.gz（解压）

命令行输入cd ZeroNet-master/plugins（定位到zeronet的插件文件夹）

命令行输入mv disabled-Bootstrapper Bootstrapper（开启零协议的跟踪功能-可选）

命令行输入mv disabled-UiPassword UiPassword（开启密码保护功能）

命令行输入cd ..（返回上一层文件夹）

命令行输入vi zeronet.conf（创建并编辑配置文件）

文件内容写入（注意空格）（键盘按下i键展示进入编辑模式，在编辑模式中输入下面内容）

[global]
ui_ip = 0.0.0.0
ui_port = 8888
ui_password = woshimima
（随你喜欢改变端口号或密码）

保存zeronet.conf并退出（按下Esc键退出编辑模式，输入侧:wq实现保存并退出）

行命令输入侧python2 zeronet.py开启zeronet

在电脑或手机的浏览器中打开http://你VPS的公网IP:8888，进入密码页面，输入侧woshimima后正式展示进入。

（如果是的IPv6地址，用请http://[你VPS的公网IP]:8888格式）


关闭你的腻子等SSH软件就行啦。
