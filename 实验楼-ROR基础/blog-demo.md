# blog-demo

* 多约定，少配置
* 不做重复的事

## 预先准备

```
sudo gem install rails

sudo apt-get install sqlite3

sudo apt-get install libsqlite3-dev

rails --version

```

## 第一步 新建

```
rails new blog --skip-bundle
```

* gem源切换

```
https://ruby.taobao.org
```

* gem安装依赖

```
bundle install
```

* 测试

```
rails server
```

访问`localhost:3000`

### 自定义手动尝试

* config/routes.rb

```
root 'welcome#index'
```

* app/controllers/ 新建 welcome_controller.rb

```
class WelcomeController < ApplicationController
  def index
  end
enb  
```

* 在app/view/ 下面新建 welcome文件夹，以及 新建 index.html.erb

```
index
```

* 访问`localhots:3000`

## 第二步 博客路由和控制器

* 使用脚手架生成三个控制器，
`posts_controller.erb,comments_controller.erb,users_controller.erb`

```
$ rails g controller posts index show admin_index create edit update destroy

$ rails g controller comments create destroy 

$ rails g controller users login logout show update
```

* 修改routes.rb

```
Rails.application.routes.draw do
  # 首页
  root 'posts#index'

  # 用户相关路由
  get '/login', to: 'users#login'
  post '/login', to: 'users#login'
  post '/logout', to: 'users#logout'
  get '/profile', to: 'users#show'
  patch '/profile', to: 'users#update'

  # 管理员增删改博文路由
  scope '/admin' do
    resources :posts, except: [:index, :show]
  end

  get '/admin/posts', to: 'posts#admin_index'

  # 博文评论的路由
  post '/posts/:id/comments', to: 'comments#create'

  scope '/admin' do
    resources :comments, only: [:destroy]
  end
end
```

* 查看路由

```
rake routes
```


## 第三步 博客的数据模型 `Active Record`

* 约定

```
数据表名：复数，下划线分隔单词（例如 book_clubs）
模型类名：单数，每个单词的首字母大写（例如 BookClub）
```

* 功能
  * 用户模型用于存储管理员信息，包含：名称，邮箱，密码等信息；
  * 博文模型用于存储博客文章，应该包含： 标题，内容，作者id字段；
  * 评论模型用于存储评论，应该包含：评论作者名字，命令内容；

* 创建User模型

```
rails g model User name:string email:string password:string
```

* 创建博文模型

```
rails generate model Post title:string  text:text user:references
```

* 创建Comment模型

```
rails g model Comment author:string content:text post:references
```

* 修改user.rb

```
class User < ActiveRecord::Base
  has_many :posts
end
```

* 修改post.rb

```
class Post < ActiveRecord::Base
  belongs_to :user
  has_many :comments
end
```

* 创建模型

```
rake db:migrate
```

* 验证

```
rails dbconsole
sqlite> .table
```

## 第四步 数据验证

```
app/model/user.rb
class User < ActiveRecord::Base
  validates :name, presence: true, length: {minimum: 2, maximum: 20}, uniqueness: true
  validates :email, presence: true, email: true, uniqueness: true
  validates :password, presence: true, length: {minimum: 6, maximum: 16}
  has_many :posts
end

app/model/post.rb
class Post < ActiveRecord::Base
  belongs_to :user
  has_many :comments
  validates :title, presence: true, length: {maximum: 20}, uniqueness: true
  validates :text, presence: true, length: {minmum: 50, maximum: 20000}
end

app/model/comment.rb
class Comment < ActiveRecord::Base
  belongs_to :post
  validates :author, presence: true, length: {minmum: 1, maximum: 20}
  validates :content, length: {minmum: 5, maximum: 500}
end
```

* 验证

```
rails console
irb> user = User.new(name: 'q')
irb> user.valid?
irb> user.errors.messages
```

## 第五步 视图

* 可以在视图中调用render方法 

```
<% render ""foot %>  # _footer.html.erb   app/views/shared/
```

* 传递变量到局部模板中去 有两种方式
`ActionView::Partials::PartialRenderer对象`

```
<%= render partial: "product" %>  
或 
<%= render "produce" %>
或
<%= render partial: "product", locals: {product: @product} %>
```

* 安装 bootstrap 和布局文件

```
gem "therubyracer"
gem "less-rails"
gem "twitter-bootstrap-rails"

bundle install

rake db:migrate 
rails g bootstrap:install
rails g bootstrap:layout
rails g bootstrap:themed Posts
```

* 编辑 posts_controller.rb


```
class PostsController < ApplicationController
  def index
    @posts = Post.all
  end

  def show
  end

  def admin_index
  end

  def create
  end

  def edit
  end

  def update
  end

  def destroy
  end
end
```

## 第六步 



