爬虫程序 3.6.2 版本已经开始支持通过设置 HTTP 代理来助力小说数据采集了。

代理默认关闭，如果需要开启则修改 `novel-crawl/config/application-common-prod.yml` 文件中的 HTTP 代理配置。

```
# HTTP 代理配置
http:
  proxy:
    # 是否开启 HTTP 代理，true-开启，false-不开启
    enabled: false
    # 代理 IP
    ip: u493.kdltps.com
    # 代理端口号
    port: 15818
```

代理 IP 可以使用免费的也可以使用付费的，已实验过[快代理](https://www.kuaidaili.com/?ref=mdpz65syhqup)提供的免费代理和付费隧道代理试用（新用户可以试用 4 个小时，只需要设置一个固定IP，云端会自动切换IP，每次请求都会自动转发到不同IP）。

![](https://youdoc.github.io/img/kuai5.png)
![](https://youdoc.github.io/img/kuai6.png)
![](https://youdoc.github.io/img/kuai7.png)

获取上图中的隧道host和HTTP端口填入上面的`application-common-prod.yml`文件中即可。





