## 项目开发说明
### 开发工具准备

**微信小程序开发工具：** 因为这个程序的流程较为复杂，所以通过微信小程序进行模拟登陆。

**数据管理工具：** 推荐navicat，如果是Windows可以上链接: https://pan.baidu.com/s/1oWsei96FtUMJE2un1HTKhw  密码: jj6d（QQ 群里也有）
如果是 mac 端可以上 https://www.macwk.com 这个网站下载盗版。

**代码编辑器：** Visual Studio Code，PHPStorm

**运行环境：** Vmware 虚拟机 或者 docker 搭建

### 项目细节说明

#### 项目总配置文件 .env
这个文件是总项目程序的配置文件，其中关注这几项：
```bash
APP_KEY=base64:xduur0QsgRA3yab+iuIykbpAql8R8oQ/kWMlTCBWRBs=
APP_DEBUG=false
JWT_SECRET=jIuM4oCzjfcaZQfPBcY3QkO1I5UHkYWK
```
`APP_KEY`和PHP程序的加密函数有关，可以参考这篇文章
[https://laravelacademy.org/post/8920.html](https://laravelacademy.org/post/8920.html)

如果要使用laravel框架的`encrypt`函数和`decrypt`函数，就必须要生成这个东西，
要不然laravel的加密和解密将会不安全。

`APP_DEBUG`用来开启调试信息。默认情况下设置成关闭，如果想要查看项目报错信息，将APP_DEBUG改成`true`

`JWT_SECRET` 为 JWT 签名密钥。如果用 `php artisan jwt:generate`	生成 jwt 密钥，要将终端中输出的密钥手动复制到这一项上。（估计是 Bug 吧）

**本文件因为包含众多加密密钥，服务器密码等重要信息切忌将本文件上传到GitHub**

#### routes 文件夹

这个文件夹存放着该项目中所有的路由信息，也就是接口信息。

https://xueyuanjun.com/post/7707.html 这篇文章说明了如何创建 laravel 接口。

如果我们日后要添加程序接口，要在这个地方添加。路由除了可以直接和一个较为简短的匿名函数绑定，还可以和一个控制器中的某个函数绑定。

#### App\Http\Controllers 文件夹

这个文件夹中存放所有的控制器，关于控制器的说明可以参看这个文档

https://laravelacademy.org/post/8753.html

> PS：像这种控制器的生成尽量采用终端命令生成，不要自己手动创建控制器文件。

#### 获取输入请求

https://laravelacademy.org/post/8764 这个文档说明了如何在控制器中获取前段请求中传输过来的参数。

#### 安全验证

##### Csrf 漏洞

这个程序使用了 Jwt 技术对请求进行身份验证。原本我们通过 Cookie / Session 机制，将用户信息存储在 Http 数据包的 Cookie 字段中。如果浏览器存储了某个网站的 Cookie，那么这个字段会自动添加到 Http 请求中。这个机制是存在问题的，假如说一个有一个银行网站接口

用 Get 请求完成转账的操作`http://www.mybank.com/Transfer.php?toBankId=11&money=1000`，这时候加入又一个危险网站他的网站中含有这样的 Html 代码

```html
<img src=http://www.mybank.com/Transfer.php?toBankId=11&money=1000>
```

这个时候假如有一个用户之前登陆过银行网站，那么再访问这个危险网站，那么他会发现在银行账户上少了1000快。因为浏览器在请求这个图片资源的时候，会自动访问`src`中的链接，这个时候由于浏览器会自动加上用户的 Cookie，导致如果这个网站如果用了 Cookie / Session 机制，就会导致用户在毫不知情的情况下完成了转账操作。所以很显然，如果单纯使用 Cookie / Session 机制，网站的部分接口是十分危险的，很有可能会触发 `Csrf漏洞`。所以我们微精弘采用了 Jwt 机制。

对 Csrf 比较感兴趣的可以看这个文章：

https://www.cnblogs.com/hyddd/archive/2009/04/09/1432744.html

##### Jwt 说明

Jwt 就是在请求的时候会将用户认证信息存储在一个叫做 Authorization 的 Http 请求头里面，因为这个头浏览器不会自动加上，除非网页前端特意设置。所以这样就直接规避了 Csrf 漏洞。同时 Jwt 所携带的用户信息可能是这样的一串字符串：

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

这个字符串被`.`分成了三部分。

其中第一部分定义了生成签名的算法，第二部分定义了用户信息，第三部分存储了JWT认证信息的签名。

这个 JWT 是由服务器生成然后传输给用户的。

重点是这个签名，签名由加密算法生成，如果黑客不知道我们环境配置文件中的 JWT secret 的值，他就无法伪造签名。我们的后端程序会自己通过前两个部分运算出一个签名，然后和传输过来的签名进行对比，如果对比成功，那么说明这个 JWT 信息合法。因为黑客只要修改用户信息那部分一个字，就会导致后端运算出的签名和传输过来的签名不一样。所以 JWT 用来存储用户信息是相当安全的。

##### 使用安全验证中间件

本微精弘程序定义了一个中间件，通过中间件的调用我们可以很方便的给我们的借口加上权限验证。

我们先来了解一下什么是中间件。https://laravelacademy.org/post/8739.html

我们微精弘中可以分配到路由的中间件有：

```php
protected $routeMiddleware = [
        'auth' => \Illuminate\Auth\Middleware\Authenticate::class,
        'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
        'bindings' => \Illuminate\Routing\Middleware\SubstituteBindings::class,
        'can' => \Illuminate\Auth\Middleware\Authorize::class,
        'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
        'throttle' => \Illuminate\Routing\Middleware\ThrottleRequests::class,
        'jwt.auth' => \Tymon\JWTAuth\Middleware\GetUserFromToken::class,
        'jwt.refresh' => \Tymon\JWTAuth\Middleware\RefreshToken::class,
        'jwt.api.auth' => \App\Http\Middleware\GetUserFromToken::class,
        'cors' => \Barryvdh\Cors\HandleCors::class,
    ];
```

其中 `jwt.api.auth`就是我们想要的中间件。其中`jwt.api.auth`就是改中间件的key，如果我们要在某个接口的控制器执行前先执行这个验证jwt的中间件，可以采用这样的方式：

```php
Route::get('/YourRouteHere', function () {
    //
})->middleware('jwt.api.auth');
```

这样就可以给我们的接口自动加上 JWT 验证了，只有通过 JWT 中间件验证，才能继续执行后面的流程。

#### 关于数据库

首先我们要先了解一下 laravel 的数据库迁移功能。https://laravelacademy.org/post/2965.html。

> 切忌这个地方要用 laravel 框架的命令自动生成迁移脚本，而不是自己手动创建

下面是一个迁移的样例说明

```php
<?php

use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateFlightsTable extends Migration{
    /**
     * 运行迁移
     *
     * @return void
     */
    public function up() // php artisan migrate 之类的迁移命令会执行这里的函数
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('airline');
            $table->timestamps();
        });
    }

    /**
     * 撤销迁移
     *
     * @return void
     */
    public function down() // php artisan migrate:reset 之类的回滚操作会执行这里的函数
    {
        Schema::drop('flights');
    }
}
```

之后我们就可以在我们的控制器中加入对数据库的操作，关于数据库操作的文档，可以看这篇文档

https://laravelacademy.org/post/8830.html

我们程序主要是用了 Mysql 数据库，所以只需要关注 Mysql 相关的内容就可以了。我们微精弘读写不分离，所以不需要关心读写分离的那部分。

进行数据库操作一定要采用 laravel 提供的这种绑定参数的数据，而不是采用拼接语句的方式。否则会造成 sql 注入漏洞。

##### Sql 注入漏洞的原理

Sql 注入最主要的原因是，开发者通过拼接 Sql 查询语句和用户输入，导致黑客可以在这一步通过构造特殊的数据来让 Sql 查询语句的语义发生改变，~~然后就能删库跑路了。~~

假如有一个关于 Sql 查询的样例PHP程序是这样的

```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";
 
// 创建连接
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
    die("连接失败: " . $conn->connect_error);
} 

$name = $_GET['name'];
 
$sql = "SELECT id, password FROM MyGuests where name = ".$name.";"
$result = $conn->query($sql);
 
if ($result->num_rows > 0) {
    // 输出数据
    while($row = $result->fetch_assoc()) {
        echo "id: " . $row["id"]. " - Name: " . $row["name"]. " " . $row["password"]. "<br>";
    }
} else {
    echo "0 结果";
}
$conn->close();
?>
```

假如黑客的请求中的 lastname 参数是`" or 1=1 --`，这样最后拼接起来的sql查询语句就变成了

```sql
SELECT id, password FROM MyGuests where name = "" or 1=1 --;
```

结果就会导致数据库中所有用户的密码都会被输出。

## 常见 Bug

1. 如果登陆失败，或者登陆信息错误，可以尝试将后端数据库清空

   






