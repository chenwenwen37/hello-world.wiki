# 项目环境配置说明：
##  一、虚拟机安装
* VMware安装包下载地址：http://www.vmware.com/products/workstation/workstation-evaluation.html

##  二、ubuntu安装
* ubuntu安装包下载地址：http://releases.ubuntu.com/16.04.1/下载ubuntu-16.04-desktop-amd64.iso
##  三、安装Pythom3，pip3，及pyCharm Community
* Ubuntu自身装有python3.4.3，可以打开终端输入python3查看是否有安装。
* pip是python的包管理工具，可以通过输入
~$ sudo apt-get install python3-pip
输入pip3 -V检查是否安装成功
二、安装JDK
3. 安装JDK
首先查了一下Ubuntu12.04是否支持JDK8，发现还是支持的。那就放心安装吧。
参照【3】的方法，通过设置源仓库的方式安装。（如果想手动安装，请参考【5】【6】）
Important: This PPA supports Ubuntu 14.04, 13.10, 12.04 and 10.04 as well as the corresponding Linux Mint versions. Ubuntu 13.04 and 12.10 are no longer supported by Canonical
（1）返回到Home目录：“~”，然后依次执行一下几条command
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

安装过程中会跳出Oracle license对话框，选择接受就是了。
（2）安装完成后，运行"java -version"或者"javac -version"查看是否安装成功。如果得到类似如下的输出，表明安装成功了。
$ java -version
java version "1.8.0_20"
Java(TM) SE Runtime Environment (build 1.8.0_20-b26)
Java HotSpot(TM) 64-Bit Server VM (build 25.20-b23, mixed mode)
$ javac -version
javac 1.8.0_20

（3） 在【3】中说道，如果想automatically set up the Java 8 environment variables，可以使用下面的command：
"http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html"
"http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html"

sudo apt-get install oracle-java8-set-default

我使用该command后，在Terminal中运行 echo $JAVA_HOME，没有任何输出。看来是没起什么作用。有可能是在一开始配置完repository后，安装时使用该条命令，可以以后尝试一下。
UPDATED: 使用 sudo apt-get install oracle-java8-set-default，测试echo $JAVA_HOME，仍然是没有$JAVA_HOME环境变量的。还是需要手动设置。
由于一些程序在运行时可能默认需要 $JAVA_HOME 环境变量，因此还是需要设置一下环境变量的。
 
4. 配置$JAVA_HOME 环境变量
参考【4】中 Setting the "JAVA_HOME" environment variable 一节进行设置。
（1）Find out the path of your Java installation:
sudo update-alternatives --config java


（2）编辑/etc/environment文件
sudo nano /etc/environment
复制上面的路径 /usr/lib/jvm/java-8-oracle，添加如下一行
JAVA_HOME="/usr/lib/jvm/java-8-oracle"

（3） Reload该文件，使之立即生效，而不必注销并重新登录
source /etc/environment

（4）使用下面的命令测试
echo $JAVA_HOME
会输出刚才所设置的路径 /usr/lib/jvm/java-8-oracle。
5. 再次安装PyCharm
（1）cd到Downloads/pycharm-community-3.4.1/bin/目录，执行./pycharm.sh。询问是否导入settings，选择不导入->OK.
6. 设置Ubuntu下Pycharm的快捷启动方式
在Ubuntu下，每次都要找到 pycharm.sh所在的文件夹，执行./pycharm.sh，非常麻烦。最好能创建一个快捷方式。【7】
Ubuntu的快捷方式都放在/usr/share/applications，首先在该目录下创建一个Pycharm.desktop
$ sudo gedit /usr/share/applications/Pycharm.desktop

然后输入以下内容，注意Exec和Icon需要找到正确的路径

[Desktop Entry]
Type=Application
Name=Pycharm
GenericName=Pycharm3
Comment=Pycharm3:The Python IDE
Exec="/XXX/pycharm-community-3.4.1/bin/pycharm.sh" %f
Icon=/XXX/pycharm-community-3.4.1/bin/pycharm.png
Terminal=pycharm
Categories=Pycharm;
##  四、共享文件夹
###  VMware共享文件夹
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
###  VirtualBox共享文件夹
* VirtualBox内Linux系统怎样与Windows共享文件夹goto网址 http://jingyan.baidu.com/article/2fb0ba40541a5900f2ec5f07.html
* virtualbox安装增强功能时【未能加载虚拟光盘】 goto网址 http://blog.csdn.net/binbinxyz/article/details/42785849
### 五、ubuntu 安装pycharm 
> 链接：https://zhidao.baidu.com/question/1948839672470397308
> 工程项目运行安装包：
> cd到工程项目文件，例如~/code/web/执行命令sudo python setup.py develop命令
> pip安装
> 用pip逐个安装安装包文件，例如：pip 
> 解决mysql-python安装时EnvironmentError：mysql_config not fount链接：www.cnblogs.com/xiazh/archive/2012/12/12/2814289.html
### 六、安装nanomsg
1、https://github.com/nanomsg/nanomsg/releases
tar zxf nanomsg-0.8-beta.tar.gz
./configure
make
make check
sudo make install
sudo ldconfig
### 七、安装
https://github.com/tonysimpson/nanomsg-python
https://github.com/tonysimpson/nanomsg-python.git
### 八、安装
https://github.com/google/protobuf/releases
python setup.py build
python setup.py test
python setup.py install> 