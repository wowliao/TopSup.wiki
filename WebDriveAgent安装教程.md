# 开始
### 尽量升级Xcode到最新版
### 从github上下载代码
git clone https://github.com/facebook/WebDriverAgent
### 运行初始化脚本
./Scripts/bootstrap.sh
该脚本会使用Carthage下载所有的依赖，使用npm打包响应的js文件
####注：若电脑上没有Carthage,请先安装 brew install carthage
### 执行完成后，直接双击打开WebDriverAgent.xcodeproj这个文件。
# 设置证书
### 画圈的地方，从左向右依次点击。最后Team那一栏，选择你的开发者证书帐号。
![](https://github.com/wowliao/TopSup/blob/master/config/1.png)
接着在TARGETS里面选中WebDriverAgentRunner，用同样的方法设置好证书
![](https://github.com/wowliao/TopSup/blob/master/config/2.png)
如果是免费版的个人证书，还需要修改下WebDriverAgent的BundleID，随便加点后缀，只要不跟其他人的重名就好 （这里参考了macaca的一篇文章 https://testerhome.com/topics/8085 ）
![](https://github.com/wowliao/TopSup/blob/master/config/3.png)
# 运行与测试
### 菜单栏选择目标设备
![](https://github.com/wowliao/TopSup/blob/master/config/4.png)
### Scheme选择WebDriverAgentRunner
![](https://github.com/wowliao/TopSup/blob/master/config/5.png)
### 最后运行 Product -> Test
####一切正常的话，手机上会出现一个无图标的WebDriverAgent应用，启动之后，马上又返回到桌面。这是很正常的不要奇怪。
####此时控制台界面可以看到设备的IP。如果看不到的话，使用这种方法打开
![](https://github.com/wowliao/TopSup/blob/master/config/6.png)
通过上面给出的IP和端口，加上/status合成一个url地址。例如http://192.168.2.1:8100/status，然后浏览器打开。如果出现一串JSON输出，说明WDA安装成功了。
# 端口转发
有些iPhone机器通过手机的IP和端口不能访问，此时需要将手机的端口转发到Mac上。
$ brew install limobiledevice
$ iproxy 8100 8100
使用iproxy --help 可以查到更具体的用法。 这时通过访问http://localhost:8100/status确认WDA是否运行成功。

## 而inspector的地址是http://localhost:8100/inspector， inspector是用来查看UI的图层，方便写测试脚本用的