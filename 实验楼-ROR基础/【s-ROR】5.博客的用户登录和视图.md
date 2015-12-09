视图页面的实现
在之前的课程内容中，我们设计了博客项目的控制器，数据库模型，并在博客项目中安装了 Bootstrap 框架，同时借助rials g bootstrap:themed Posts命令生成了PostsControoler相关的视图，这一节中我们实现了博客项目中的各个视图。由于篇幅有限，我们就不讲解具体每个视图的实现过程了，下面直接让我们看下实现子页面后的效果。

本小节实验的代码位于: http://git.shiyanlou.com/shiyanlou/shiyanlou_cs103/src/master/chapter5/blog 目录中。我们可以通过以下命令启动博客项目：

$ cd ~/Code
$ git clone  http://git.shiyanlou.com/shiyanlou/shiyanlou_cs103.git rails_base
以上命令我们克隆了本课程的代码到rails_base目录，接着我们进入~/Code/rails_base/chapter5/blog目录，开始安装博客项目依赖的gem包：

$ cd ~/Code/rails_base/chapter5/blog
$ bundle install
$ rake db:migrate
接着启动博客项目：

$ rails s
接着在浏览器中访问http://0.0.0.0:3000，可以看到首页效果如下：

此处输入图片的描述

接着我们依次，点击 Manage，Profile和Login 按钮，会有如下效果：

Manage 页面，用于管理员管理博文 此处输入图片的描述

Profile页面，用于管理员修改个人登录信息

此处输入图片的描述

你会发现 Profile页面显示是错误的，这是由于我们没有添加用户数据，导致的。在我们的博客项目中，我们只有一个管理员用户，这个用户用于创建博文。可以通过下面的方法添加这个用户。

在项目目录中执行命令rails console，然后通过User.create(name: "shiyanlou", email: "support@shiyanlou.com", password: "shiyanlou")命令创建用户。创建过程截图如下：

此处输入图片的描述

在上图中，我们创建用了一个名称和密码都为shiyanlou的用户，他的邮箱是support@shiyanlou.com，当我们创建完成后还使用User.first方法对该用户进行了查询操作。用户创建成功后，再次访问Profile页面，可以看到以下页面

此处输入图片的描述

Login页面，用于登录
此处输入图片的描述

如果你比较仔细的话，会发现每个页面下方都包含一些debug信息，显示了访问页面时执行的控制器和控制器方法的名称，就如上图红框中信息一样。这是因为我们在博客项目的布局文件app/views/layouts/applications.erb.html文件中加入了以下一行代码：

<%= debug(params) if Rails.env.development? %>
到这里整个博客项目的所有视图就实现完成了，如果你要查看具体的代码，可以查看app/views/目录下的视图文件源码。如果你够细心的话，应该能发现Manage页面按钮和Login页面按钮应该不能同时出现的，管理员未登录时，应该显Login登录按钮，而管理员登录后，只应该显示Manage管理按钮和Logout登出按钮。这就涉及到判断用户登录状态了，下一节中我们将实现这些功能。

用户登录功能
has_secure_password方法
为了实现用户登录功能，肯定需要一个地方用户存储用户的密码。在之前实验中我们已经使用命令rails g model User name:string email:string password:string创建了用户数据库模型，在这个模型中，我们使用password字段存储用户的密码。但是显然，这样的处理方式是不合适的，因为用的密码是明文存储的，如果数据库被拖库，那么任何人就可以得到管理员的密码。好在我们可以在用户数据模型中使用 Rails 中的 has_secure_password方法。使用这个方法后，会自动添加以下功能：

在数据库中的用户表的 password_digest 列存储安全的密码哈希值；
获得一对虚拟属性password和password_confirmation，之所以是虚拟的是因为这对属性不会存储到数据库中；
获得authenticate方法，如果密码正确，则返回对应的用户对象，否则放回 false；
要使用 has_scecure_password 方法，唯一的要求是用户模型中需要有名为password_digest的属性。也就是说我们需要将之前生成的用户模型中的password字段修改为password_digest。

修改数据模型的字段，我们可以采用在第三节实验中学习果的数据迁移的方法。首先用以下方法，创建一个迁移：

$ rails g migration RenamePasswordColumnInUser
以上命令会生成一个形如db/migrate/20151105103638_rename_password_column_in_user.rb的文件，编辑这个文件，修改成以下内容：

class RenamePasswordColumnInUser < ActiveRecord::Migration
  def change
    rename_column :users, :password, :password_digest
  end
end
接着运行命令rake db:migrate：

 $ rake db:migrate                                                                                        
== 20151105103638 RenamePasswordColumnInUser: migrating =======================
-- rename_column(:users, :password, :password_digest)
   -> 0.0501s
== 20151105103638 RenamePasswordColumnInUser: migrated (0.0502s) ==============
这样，字段password就修改成password_digest啦。

同时使用has_secure_password，需要安装bcrypt gem。编辑 Gemfile，添加一行以下内容:

gem 'bcrypt', '~> 3.1.7'
然后执行以下命令安装该gem：

$ bundle intall
目前为止，has_secure_password 方法就可以使用了。

用户登录功能的实现
用户登录功能的实现依赖于session的使用，如果用户登录认证成功后，就将用户认证信息写入到session中，这样用户随后访问各个页面时，就会都被认为登录成功。同时用户退出登录后，将用户认证信息从session中删除，这样用户在再次访问其他页面时就会被人会已经退出。用户登录的基本原理就是如此。至于为什么用户在访问其他页面时，也会携带认证信息，是由于写入session的数据，会自动保存到浏览器的cookie中。

在上一节式样中，我们已经准备好使用 Rails 的has_secure_password了，首先在app/models/user.rb文件中的User模型中，增加has_secure_password方法，现在app/models/user.rb的内容为以下代码：

class User < ActiveRecord::Base
  validates :name, presence: true, length: {minimum: 2, maximum: 20}, uniqueness: true
  validates :email, presence: true, uniqueness: true, format: { :with => /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]{2,})\Z/ }
  validates :password, presence: true, length: {minimum: 6, maximum: 16}
  has_many :posts

  has_secure_password
end
上面的代码相对于我们在之前实验修改的代码区别在于不仅仅增加了has_secure_password方法，还修改了对email字段的验证方法。

由于我们会在视图中判断用户是否已经登录，所以需要我们写一些帮助方法，这些帮助方法写在app/helpers/users_helper.rb文件中，以下就是我们编写的代码，代码的含义请看注释：

module UsersHelper
  # 一旦用户名和密码正确，则登录成功，同时在session中记录用户的认证信息
  # 这里我们只是简单的记录用户的id
  def log_in(user)
    session[:user_id] = user.id
  end

  # 获取当前登录用户
  def current_user
    # 判断session是否有用户ID
    if (user_id = session[:user_id])
      @current_user ||= User.find(user_id)
    end
  end

    # 用来判断用户是否登录
    def logged_in?
      !current_user.nil?
    end

    # 退出登录
    def log_out
      session.delete(:user_id)
      @current_user = nil
    end

    # before_action, 用于检测用户是否登录，未登录的话则跳转到登录界面
    def require_login
      if !logged_in?
        redirect_to login_path
        return
      end
    end

end
上面的代码创建了一些列方法用于登录和登出用户，log_in方法用于登录用户，log_out用于登出用户，logged_in?方法用于在视图中判断用户是否已经登录，比如只有已登录用户才能看到Profile页面的链接按钮。同时我们在代码最后添加了一个require_login方法，该方法用于控制哪些只有登录用户才能执行的控制器方法行。同时我们修改了UsersController的代码，app/helpers/users_helper.rb修改后的代码如下：

class UsersController < ApplicationController
  # 使用 app/helpers/users_helper.rb 中方法
  include UsersHelper

  # 除了登录页面，其他页面都需要在登录后访问
  before_action :require_login, except: [:login]

  # 登录用户
  def login
    if logged_in?
      redirect_to admin_posts_path
      return
    end
    # 只有 POST 访问时，才对用户进行认证
    if request.post?
      name = params[:user][:name]
      password = params[:user][:password]
      user = User.find_by(name: name)
      # 用户可以使用用户名或者邮箱登录
      if !user
        user = User.find_by(email: name)
      end
      if user && user.authenticate(password)
        log_in(user)
        # 登录成功后，跳转到博文页面
        redirect_to admin_posts_path
        return
      else
        flash.now[:danger] = "Invalid name or password"
      end
    end
  end

  # 退出登录
  def logout
    log_out if logged_in?
    redirect_to root_path
  end

  def show
    @user = User.first
  end

  # 用于更新管理员信息
  def update
    @user = User.find(params[:user][:id])
    if @user.update(user_params)
      flash[:success] = "Your password is: " + params[:user][:password]
      redirect_to profile_path
    else
      # 如果更新失败，则显示相关错误信息
      render 'show'
    end
  end

  private
    def user_params
      params.require(:user).permit(:name, :email, :password)
    end
end
代码中login动作用于显示登录页面和接收登录的参数，同时支持使用用户名和邮箱登录，其中update方法用于更新用户的信息。

在上一小节实验中可以看到Manage，Profile 页面未登录情况下也是能访问的，现在我们更改为只允许登录后才能访问。首先，更改app/views/layouts/application.html.erb 中显示菜单的部分代码为如下：

          <ul class="nav navbar-nav pull-right">
            <% if logged_in? %>
              <li><%= link_to "Manage", admin_posts_path  %></li>
              <li><%= link_to "Profile", profile_path  %></li>
              <li><%= link_to "Logout", logout_path %></li>
            <% else %>
              <li><%= link_to "Login", login_path %></li>
            <% end %>
          </ul>
以上代码中使登录和未登录用户显示了不同的菜单。在模板中我们使用了app/helpers/users_helper.rb文件中 logged_in?方法，这是怎么做到的呢？因为在app/helpers/application_helper.rb有以下一行代码：

include UsersHelper
这行代码，将app/helpers/users_helper.rb中定义的方法加入到了ApplicationHelper中，而ApplicationHelper默认就可以在视图文件中使用。

上述的内容只是做到了显示不同的菜单，显然我们还要限制控制器的相关方法只有登录用户才能访问。

在 UsersController也就是app/controllers/users_controller.rb文件中加入以下代码：

include UsersHelper
before_action :require_login, except: [:login]
以上代码中，第一行include UserHelper将app/helpers/users_helper.rb定义的方法加入到UsersController中，第二行中，我们使用before_action方法指定了，除了执行login动作前不执行require_login方法外，其他动作执行前都需要执行require_login方法。也就是说，其他方法都要求用户登录。

类似的，我们需要分别在PostsController和CommentsController中加入相关代码，只不过befreo_action的第二个参数except的值有所不同。

经过以上步骤，我们的用户登录功能就完成了。该小节中所有相关代码位于本课程Rails基础入门代码库项目的chapter5/blog-v1目录中。下面我们将chapater5/blog-v1中的博客项目运行起来。

$ cd ~/Code
$ git clone  http://git.shiyanlou.com/shiyanlou/shiyanlou_cs103.git rails_base
以上命令我们克隆了本课程的代码到rails_base目录，接着我们进入~/Code/rails_base/chapter5/blog-v1目录，开始安装博客项目依赖的gem包：

$ cd ~/Code/rails_base/chapter5/blog-v1
$ bundle install
$ rake db:migrate
我们还需要创建一个管理员账户，可以通过rails console命令进行：

$ rails console
irb> User.create(name: "shiyanlou", email: "support@shiyanlou.com", password: "shiyanlou")
上面的命令中，我们通过User.create方法创建了管理员用户，还记得我们之前讲过的has_secure_password方法吗？使用该方法后，用户数据模型将有一个虚拟的字段password，这里我们使用这个字段来指定用户的密码是shiyanlou。上面的命令执行效果如下图：

此处输入图片的描述

可以看到，我们指定的密码shiyanlou经过加密后存储在password_digest字段。到这里，我们可以启动博客项目了：

$ rails server
然后访问博客项目首页试试看，未登录前，我们只能看到这样的菜单：

此处输入图片的描述

点击Login，输入我们之前创建的用户名shiyanlou，以及密码shiyanlou后发现登录成功，这时候菜单如下图所示：

此处输入图片的描述

现在我们可以点击Profile页面，修改我们的个人信息了:

此处输入图片的描述

当我们填写的数据被User数据模型中定义的验证方法验证失败时，会显示相关错误：

此处输入图片的描述

你还可以点击Logout退出，登录然后再次访问http://localhost:3000/profile页面，会发现，总是会重定向到/login页面，这是由于我们之前添加了类似before_action :require_login, except: [:login]这样的代码导致的。

本节实验中，我们实现了博客项目的各个视图以及用户登录功能。下一节实验中，我们将实现博文的发布和评论功能。