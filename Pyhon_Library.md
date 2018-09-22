# Python 安装
## 1.安装pyqt5
[Python、pyqt5的安装](https://github.com/GeHaha/Python_Library/wiki/Python%E7%9A%84%E5%AE%89%E8%A3%85)


## 2.罗伟富设计模式


## 安装PyQt5
###### Pyqt5.6 exe是适配python3.5的，现在Anaconda已经python3.6了，如果安装这个exe，会导致Anaconda Nevigator 和spyder打不开，经过几番询问度娘和谷哥，发现从Pyqt5.7开始，不会再提供exe的版本。
## Anaconda 中默认的python3.6降为python 3.5(WIN 7 支持）
### 1. 为什么选择Anaconda？
###### Anaconda解决了Python使用痛点。Python好用但是令人头疼的就是库管理与Python不同版本的问题，特别是Windows环境下。
### 2. 什么是Anaconda?
###### Anaconda是一个用于科学计算的Python发行版，支持 Linux, Mac, Windows系统，提供了库管理与环境管理的功能，可以很方便地解决多版本python并存、切换以及各种第三方库安装问题。Anaconda利用可视化界面/命令conda来进行package和environment的管理，并且已经包含了Python和相关的配套工具。
[Anaconda官方下载](https://www.continuum.io/downloads )
### 3.为什么要降低python版本
###### Anaconda对应的4.2.0版本是python3.5版本，最新版5.1对应python3.6，而win7只支持3.5版本。
### 4. 修改默认python版本
1. Create the new environment:（创建新环境）
* 通过“开始”打开Anaconda Prompt  ，再输入以下命令：
> `conda create -n py35 python=3.5 anaconda`
###### NOTE:  py35 是新环境的名字. anaconda is the metapackage that includes all of the Python packages comprising the Anaconda distribution. python=3.5 is the 安装在新环境的python新版本. 也可以是其他包，比如 numpy=1.7
* 新环境创建成功后可以在Anaconda安装目录中的envs文件夹中查到。
2. 激活该新环境新环境 
> `activate py35`
3. 确认当前环境是否为新环境
> `conda info --envs`
###### 显示环境中的所有列表，当前环境带（*）标识。
###### By default, the command prompt is set to show the name of the active environment. To disable this option:
> `conda config --set changeps1 false`
###### To re-enable this option:
> `conda config --set changeps1 true`
4. 检查当前环境下的python版本
> `python --version`
## PyQt5：将ui文件转换成py文件
1. pyuic
###### 初次使用pyuic5转换ui文件时，可能会遇到如下报错：
> `ModuleNotFoundError:No Module named PyQt5.sip`
###### 解决办法，首先卸载pyqt5
> `pip uninstall pyqt5`
######卸载成功以后在重新安装
> `pip install pyqt5-tools`
###### 转换文件
> `pyuic5 -o mian.py mainwindow.ui`

## 罗伟富设计模式
* 监听模式
* 适配模式
* 状态模式
* 单例模式
* 职责模式
* 中介模式
* 代理模式
* 装饰模式
* 工厂模式
* 迭代模式
* 策咯模式
* 命令模式
* 备忘模式
* 享元模式
* 外观模式
* 访问模式
* 设计模式
* 过滤器模式
* 对象池技术
* 回调机制

