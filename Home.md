# 项目环境配置说明：
##  一、虚拟机安装
* VMware安装包下载地址：http://www.vmware.com/products/workstation/workstation-evaluation.html

##  二、ubuntu安装
* ubuntu安装包下载地址：http://releases.ubuntu.com/16.04.1/下载ubuntu-16.04-desktop-amd64.iso
##  三、安装Python，pip，及pyCharm Community
* Ubuntu自身装有Python 2.7.12，可以打开终端输入python2查看是否有安装。
* pip是python的包管理工具，Python 2.7默认带有pip 8.1.1 也可以通过输入
~$ sudo apt-get install python-pip
输入pip -V检查是否安装成功
* 安装PyCharm
go to (https://www.jetbrains.com/pycharm/download/#section=linux) 选择community版本下载，把下载包放到某个文件夹下面，如Downloads，输入cd+Downloads/pycharm-community-3.4.1/bin/目录，解压文件，执行./pycharm.sh。
##  四、VMware共享文件夹
* 启动以后，单击VMware上面菜单栏中的虚拟机——VMware tool。
* 右击VMware tool安装包，有一个解压的选项，单击——选择路径然后新建一个文件夹——解压即可。使用命令也很简单。
* 安装VMware tool
打开刚刚解压的文件路径，打开，然后找到刚刚解压的文件的文件夹——找到vmware——install.pl.文件，双击后如图。选择第一个，即可，等待一下，即可完成安装。
使用命令运行也很简单，直接在文件所在目录打开控制台，输入./vmware-install.pl即可。
* 设置共享文件夹
1. 退出linux系统，找到虚拟机的菜单栏，里面有一个虚拟机——设置选项。
2. 单击设置后，选择选项按钮，进入选项界面。
3. 在选项的界面有一个共享文件夹的选项，单击，在右侧我们就可以选择win系统中的文件夹进行共享了。
4. 首先将共享文件夹设置为始终启用，这样在下次使用的时候就会自动的开启了。
5. 然后单击添加按钮，添加之后就可以选择你的主机（win）中的文件路径。然后单击继续，确定即可，我的之前添加过了这里就不在演示了。
*  linux下读取文件
1. 进入你的linux系统，打开你的computer中的磁盘。
2. 选择mnt/hgfs，然后你就可以看到你刚刚共享的文件夹了，打开以后，文件夹中的文件就会出现在你面前的。 
### 五、ubuntu 安装pycharm 
> 链接：https://zhidao.baidu.com/question/1948839672470397308
> 工程项目运行安装包：
> cd到工程项目文件，例如~/code/web/执行命令sudo python setup.py develop命令
> pip安装
> 用pip逐个安装安装包文件，例如：pip 
> 解决mysql-python安装时EnvironmentError：mysql_config not fount链接：www.cnblogs.com/xiazh/archive/2012/12/12/2814289.html

### 六：安装node js和bower环境
sudo apt-get install nodejs-legacy

sudo apt-get install npm

sudo npm install bower