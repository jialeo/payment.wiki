## 配置

```php

$config = array(
	 //支付宝分配给开发者的应用ID
	'app_id' => '',
	
	//签名方式,现在只支持RSA2
	'sign_type' => 'RSA2',
	
	//支付宝公钥(证书路径或key,请填写绝对路径)
	'ali_public_key' => '/your/path/cert/alipay/alipay_rsa_public_key.pem',
	
	//用户应用私钥(证书路径或key,请填写绝对路径)
	'rsa_private_key' => '/your/path/cert/alipay/alipay_rsa_private_key.pem',
	);
),
```


## 即时到账接口

1. 判断设备选择实例化

Web网页
```php
$alipay = new \JiaLeo\Payment\Alipay\WebPay($config);
```
Wap(手机网页)
```php
$alipay = new \JiaLeo\Payment\Alipay\WapPay($config);
```
App
```php
$alipay = new \JiaLeo\Payment\Alipay\AppPay($config);
```

2. 设置支付参数

代码示例:
```php
$pay_data = array(
    'body' => $data['body'], //内容
    'subject' => $data['subject'], //标题
    'out_trade_no' => $out_trade_no, //商户订单号
    'timeout_express' => '30m', //取值范围：1m～15d。m-分钟，h-小时，d-天，1c-当天
    'total_amount' => $data['amount'], //支付价格(单位:分)
    'passback_params' => $alipay->setPassbackParams($return_params), //额外字段，回调时
    'notify_url' => 'http://domain/api/alipay/notifies', //后台回调地址
    'return_url' => 'http://domain/api/alipay/success' //支付成功后跳转的地址
);

```

3. 调用执行函数

代码示例:
```php
$url = $alipay->handle($pay_data);

if ($data['device'] == 'app') {
    return $url;
} else {
    return redirect($url);
}
```

4. 处理支付宝回调

```php
$alipay = new \JiaLeo\Payment\Alipay\Notify($config);

try {
    //验签
    $data = $alipay->handle();
}
catch (\Exception $e) {
    $error_msg = $e->getMessage();
    $alipay->returnFailure();
}


```

