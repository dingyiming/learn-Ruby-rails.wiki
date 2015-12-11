

## Ruby on Rails 目录结构

```
+ app/  #控制器、模型、视图、帮助方法、邮件、静态资源
+ bin/  #rails脚本
+ config/ #路由、数据库等
+ db/     #数据库模式、迁移文件
+ lib/    #扩展模块
+ log/    #日志
+ public/ #公共资源
+ test/   #单元测试
- config.ru Rack服务器的程序设置、用于启动程序
- Gemfile,Gemfile.lock #指定Gem依赖，用于bundler gem
-Rakefile #保存并加载可在命令行中执行的任务，可添加任务在lib/tasks中
```

## 新建项目

```
rails new blog

bundle install #gem安装依赖
```

* gem源切换为 `http://mirrors.aliyuncs.com/rubygems/`
* gem包即ruby包，使用Bundler工具，http://bundler.io/

## 运行

```
rails server
```

访问 `localhost:3000`
