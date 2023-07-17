2.2.14.8 内部实现了httpdns,如果app所使用的httpdns版本和im有冲突,可以使用2.2.14.6外部实现方法\r
2.2.14.6 版本去掉了referee的请求,保留原有的ip跳转逻辑,如果所有的ip都出现异常,可以通过外部httpdns实现保护

实现httpdns 需要添加观察者
 
[self.imjClient setIMHttpDnsConfig:self];

并实现回调函数

- (NSString *)ipFromHttpdns:(NSString *)domain
{
    NSString *str = [_client getIPbyHost:domain];
    return str;
}

im本身有自己的防域名劫持逻辑,httpdns是否实现看具体需求