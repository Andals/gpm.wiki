# 概述

这个工具用来解决golang中的包的依赖管理问题，使用的是go1.5中引入的vendor特性：[govendor](http://tonybai.com/2015/07/31/understand-go15-vendor/)

实现上参照npm做了个简单的实现，故命名为gpm。

[demo项目](https://github.com/Andals/gpm-demo)

# 使用方法

## 部署

```
git@github.com:Andals/gpm.git
cd gpm
./deploy/deploy.sh host1 host2 ...
```

这会将andals-gpm安装至目标主机的/usr/local/bin下

## 项目中使用

### 安装所需依赖

```
cd $prjHome
andals-gem install
```