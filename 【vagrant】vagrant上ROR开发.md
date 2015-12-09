# vagrant上ROR开发

## 预备

* 安装好vagrant (Ubuntu环境)

## ROR环境配置

* 安装rvm (Ruby管理工具)

```
curl -sSL https://get.rvm.io | bash -s stable
```

* 更新rvm

```
rvm get stable
```

* rvm命令生效：`source /home/webmaster/.rvm/scripts/rvm`，或者退出当前登录 shell，再次登入。

* rvm -v 查看版本

* rvm list known 查看可安装的 Ruby 版本

* 安装ruby

```
rvm install 2.2.0
```


* 安装rails4.2

```
sudo gem install rails
```

* 找个目录新建项目

```
rails
```

## ROR新建项目