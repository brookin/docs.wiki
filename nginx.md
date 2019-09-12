## 负载均衡

### tcp stream 

宕机后，再启动，配置未生效。

```
max_fails=10 fail_timeout=60s
```