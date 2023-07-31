# laravel发邮箱


## 基础使用
1.在 Laravel 中发送邮件可以使用内置的 Mail 类。首先需要在 .env 文件中配置邮件服务商的信息
```
MAIL_MAILER=smtp
MAIL_HOST=smtp.qq.com
MAIL_PORT=465
MAIL_USERNAME=你的QQ邮箱账号
MAIL_PASSWORD=你的QQ邮箱授权码
MAIL_ENCRYPTION=ssl
MAIL_FROM_ADDRESS=发件人邮箱地址
MAIL_FROM_NAME=发件人名称

```
2.控制器方法
```
use Illuminate\Support\Facades\Mail;
 public function email(Request $request, $id)
    {
  
        $email = ;
        $code = rand(1000, 9999);
 
        //使用blade模板发送(引用的模板)
        Mail::send('admin.emails.email', ['code' => $code], function ($message) use ($email) {
            $message->to($email)->subject('水蜜桃的夏天');
        });

        if (Mail::failures()) {
            return ["code" => 0, "msg" => "error"];
        }
        return ["code" => 1, "msg" => "success"];
    }

```
3.blade模板
```
<!DOCTYPE html>
<html>
<head>
	<title>邮箱测试模板</title>
</head>
<body>
	<h1>您的验证码是，{{$code}}！</h1>
	<p>请在一分钟内注册，啦啦啦啦啦啦啦！！！！</p>
</body>
</html>
```
::: warning 注意事项

- qq邮箱授权码申请
:::


**如遇到其他问题，建议您仔细阅读uniapp的 [Map说明](https://uniapp.dcloud.io/component/map)**

**如您有其他地图方面的定制开发，您可以联系作者**


