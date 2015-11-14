CocaPods是用于管理swift项目中包依赖的一个工具，由于GFW的原因，直接下载安装比较麻烦，需要对下载地址进行更改。具体指令如下（一下涉及的操作均在OSX系统下进行）：

1、移除ruby工具默认的下载地址
gem sources --remove https://rubygems.org/

2、加入国内的ruby工具下载地址
gem sources -a https://ruby.taobao.org/

3、安装cocoapods
sudo gem install cocoapods