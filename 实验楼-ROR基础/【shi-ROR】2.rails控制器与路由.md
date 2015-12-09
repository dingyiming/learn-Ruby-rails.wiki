

## 控制器

Action Controller 是 MVC 中的 C（控制器）。

路由决定使用哪个控制器处理请求后，控制器负责解析请求，生成对应的请求。

Action Controller 会代为处理大多数底层工作，使用易懂的约定（记住：多约定，少配置），让整个过程清晰明了。

在大多数按照 REST 规范开发的程序中，控制器会接收请求，从模型中获取数据，或把数据写入模型，再通过视图生成 HTML。

如果控制器需要做其他操作，也没问题，以上只不过是控制器的主要作用。

因此，控制器可以视作模型和视图（数据库）的中间人，让模型中的数据可以在视图中使用，把数据显示给用户，再把用户提交的数据保存或更新到模型中。

控制器其实也是一个数据枢纽。

之所以这么说，是因为通过浏览器提交的数据比如：URL查询字符串，POST的数据等，又如从数据库中查询得到的数据，都会在控制器中做一些处理，然后转发给其他对象。比如，控制器从浏览器提交的数据中，解析出各种参数，然后根据这些参数在数据库中操作对象，最后将操作的结果通过视图展示给用户。

### 控制器组成

在 Rails 中，控制器其实就是一个类，继承自ApplicationController，在上一节的实验中，我们有看到welcome控制器，其代码如下：

```
class WelcomeController < ApplicationController
    def index
    end
end    
```

可以看到其也继承自ApplicationController。

我们上面上面说到，Rails 应用接到请求后，路由决定执行哪个控制器和控制器的哪个动作。

这里的动作，就是控制器的各种方法，比如上面代码中的index方法。

同时在 默认约定 的情况下，当用户访问`/welcome/indexurl`的时候，路由会`默认执行 WelcomeController的index方法`，可以看到这是和URL一一对应的。

```
class ClientsController < ApplicationController
    def new
    end
end    
```

如果按照默认路由，当用户访问`/clients/new`新建客户，Rails会创建一个ClientsController实例，运行new方法。同时我们注意到在上面这段代码中，即使new方法是空的也没办法，因为`默认会渲染new.html.erb`视图，除非指定执行其他操作。

### 控制器中的参数

控制器的动作中，往往需要获取用户发送的数据，或其他参数。

在网页程序中参数分为两类。

第一类随 URL 发送，即 URL 中 ? 符号后面的部分，一般被称为查询字符串。

第二类经常称为POST 数据，一般来自用户填写的表单。之所以叫做POST 数据是因为，只能随 HTTP POST 方法发送。

Rails 不区分这两种参数，在控制器中都可通过params Hash 获取，看下面的代码：

```
class ClientsController < ApplicationController
# 这个动作
```