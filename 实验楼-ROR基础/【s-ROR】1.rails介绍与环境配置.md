## 1.rails介绍与环境配置

### Rails 介绍

Ruby on Rails是一种结合Ruby语言与Rails平台的一种网页编程语言，Ruby语言以自然、简洁、快速著称，全面支持面向对象程序设计，而Rails则是Ruby广泛应用方式之一，在Rails平台上设计出一套独特的MVC开发架构，采取模型（Model）、外观（View）、控制器（Controller）分离的开发方式，不但减少了开发中的问题，更简化了许多繁复的动作。

Rails的官方网站是 http://rubyonrails.org/， 官方网站上关于Rails的详尽资料，你可以在此网站上查询各种Rails API。同时Rails也有中文网站：http://guides.ruby-china.org/ 。

在学习Rails的过程，牢记以下两点，将对我们的学习大有帮助：

* 多约定，少配置
* 不做重复的事

Rails是一个很庞大的框架，包含了网站开发的方方面面，下面我们将通过一个简单例子来看看Rails是怎么样运行起来的。

### Rails基础

#### 环境配置

开始每一个Rails应用前，都少不了环境配置。Rails既是Web框架，同时也是一个命令，通过该命令，我们可以初始化一个Rails应用。在实验楼的环境中，已经默认安装好Rails框架，如果你需要手动安装，可以通过以下方式安装：

```
sudo gem install rails

rails --version

```

* sqlite安装

```
sudo apt-get install sqlite3

```

同时为了保证Rails的sqlite相关的gem能正常使用，需要安装 sqlite 的开发文件，如果不安装的话，会发现后文中的bundle install命令会执行失败：

```
sudo apt-get install libsqlite3-dev
```

### 创建第一个应用

Rails不仅仅是一个框架，而且是一个命令，通过rails命令我们可以进行很多操作。
比如我们可以通过rails new app_name创建我们的应用，该命令会创建一个名为app_name的应用目录，这个目录中包含我们需要开发整个app_name网站的所有相关代码。下面让我们尝试下：

```
rails new blog
```

![](https://dn-anything-about-doc.qbox.me/document-uid5348labid1449timestamp1446278660533.png/wm)


这是由于默认情况下`rails new blog`命令不仅仅会初始化blog应用目录，

而且会通过 Bundler 工具根据`默认创建的Gemfile（这里是blog/Gemfile)` 安装blog应用依赖的所有 gem 包。

而默认情况下，Gemfile中使用gem源是 `https://rubygems.org `，这个地址对于国内访问来非常慢，所以我们需要修改这个源，加快速度。我们可以直接通过 Crtl+C按键，终止`rails new blog`命令，然后进入`~/Code/blog`目录。`修改Gemfile文件`中的地址`https://rubygems.org 为 http://mirrors.aliyuncs.com/rubygems/`，然后通过以下命令安装blog应用以来的所有gem包:

```
bundle install  #通过gem安装依赖
```

到这里整个应用就创建完成了。现在可以看到blog目录下出现了很多子目录以及文件，这些子目录和文件的作用如下：

* app/ :存放程序的控制器、模型、视图、帮助方法、邮件和静态资源文件。本文主要关注的是这个文件夹。
* bin/ :存放运行程序的 rails 脚本，以及其他用来部署或运行程序的脚本。
* config/: 设置程序的路由，数据库等。
* config.ru : 基于 Rack 服务器的程序设置，用来启动程序。
* db/ : 存放当前数据库的模式，以及数据库迁移文件。
* Gemfile, Gemfile.lock : 这两个文件用来指定程序所需的 gem 依赖件，用于 Bundler gem。
* lib/ : 程序的扩展模块
* log/ : 程序的日志文件。
* public/ : 唯一对外开放的文件夹，存放静态文件和编译后的资源文件。
* Rakefile: 保存并加载可在命令行中执行的任务。任务在 Rails 的各组件中定义。如果想添加自己的任务，不要修改这个文件，把任务保存在 lib/tasks 文件夹中。
* test/ : 单元测试，固件等测试用文件。


经过上面的步骤，也许你有几个疑问：

* 有什么办法可以不让rails new命令不自动执行bundle install命令吗？
  当然是可以的，我们可以通过

```
  rails new blog --skip-bundle
```
命令，跳过自动安装依赖gem的步骤，然后修改Gemfile后，再通过bundle install命令进行安装。

* Gemfile有什么作用？Bundler又是什么？
  Gemfile文件中列出了当前应用用到的所有gem包（gem包就是各种ruby包），同时它可以根据应用的环境（比如开发环境，或者测试环境）加载不同的gem包。其实Gemfile是被Bundler工具使用的，也就是bundle命令。关于Bundler的更多信息，可以参考：http://bundler.io/


### 运行rails应用

```
rails server  
```

`localhost:3000`

![](https://dn-anything-about-doc.qbox.me/document-uid5348labid1449timestamp1446281331822.png/wm)

MVC => 路由---> Controller  ---> View(eRuby)

```
下面如果我们想访问localhost:3000的时候显示一些自定义信息，比如Hello 实验楼该怎么办？ 前面我们说过Rails是一个MVC框架，如果我们要自定义显示信息，就需要创建一个控制器（对应MVC中的C）和相应的视图（也就是MVC中的V）。同时我们需要一个路由，什么是路由呢？简单来说，就是一组根据我们访问的URL执行相应的控制器的规则。也就是路由能根据访问URL以及请求的参数，执行对应的控制器。

控制器用来接受向程序发起的请求。路由决定哪个控制器会接受到这个请求。一般情况下，每个控制器都有多个路由，对应不同的动作。动作用来提供视图中需要的数据。

视图的作用是，以人类能看懂的格式显示数据。有一点要特别注意，数据是在控制器中获取的，而不是在视图中。视图只是把数据显示出来。默认情况下，视图使用 eRuby（嵌入式 Ruby）语言编写（模板），经由 Rails 解析后，再发送给用户。
```


### 创建控制器

```
rails generate controller welcome index
```

![](https://dn-anything-about-doc.qbox.me/document-uid5348labid1449timestamp1446282370029.png/wm)


* 可以看到 `rails generate controller welcome index`命令，会创建一个名为`welcome的控制器`和一个名为`welcome的视图`，并且已经将相应的Ruby代码和相应的模板文件（也就是视图）生成。同时还生成了许多其他文件，比如测试代码，coffeescript，以及sass文件。同时还会生成相应的路由。

* 会创建名为index的访问，在`~/Code/blog/app/controllers/welcome_controller.rb `文件内容：

```
class WelcomeController < ApplicationController
  def index
  end
end
```

* 可以看到原来这里定义了WelcomeController控制器，同时该控制器包含一个index方法（动作）。

* 生成的路由在`~/Code/blog/config/routes.rb文件`，

```
Rails.application.routes.draw do
  get 'welcome/index'
```

* get 'welcome/index' 的意思是说，如果访问的是url是welcome/index则执行Welcome控制器的index方法。你还记得那句话吗？ 多约定，少配置，这里就是一种约定。

* 在浏览器输入以下地址：localhost:3000/welcome/index，

![](https://dn-anything-about-doc.qbox.me/document-uid5348labid1449timestamp1446283395937.png/wm)


* 在rails generate controller welcome index命令的输出中，我们可以看到控制器welcome的方法index对应的视图文件是app/view/welcome/index.html.erb，这里我们修改该文件就可以达到我们的目的。编辑该文件，输入

```
<h1>hello,shiyanlou</h1>
```

* 如果我们想要让blog应用的首页就显示控制器welcome的方法index对应的视图文件，该怎么办呢？回到刚才的`~/Code/blog/config/routes.rb文件，找到以 root 开头的代码行，去掉注释，变成这样：

```
root 'welcome#index'
```

* root 'welcome#index' 告知 Rails，访问程序的根路径时，交给welcome控制器中的index动作处理。get 'welcome/index' 告知 Rails，访问 http://localhost:3000/welcome/index 时，交给welcome控制器中的index动作处理。现在我们重新访问localhost:3000，效果如下：

![](https://dn-anything-about-doc.qbox.me/document-uid5348labid1449timestamp1446284108618.png/wm)

