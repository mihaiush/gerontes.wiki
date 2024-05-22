# How do you use it.

## haproxy.cfg:
```
global
    log stdout format raw local0 info
    lua-load init.lua
    tune.lua.log.loggers off
    tune.lua.log.stderr auto

defaults
    mode tcp 
    no log
    option dontlognull

resolvers default
    parse-resolv-conf

frontend system
    bind *:8090
    mode http
    no log
    stats enable
    stats uri /stats
    stats refresh 10s
    stats admin if TRUE
    http-request use-service lua.gerontes_dump if { path -m str /gdump }
    http-request use-service lua.gerontes_get if { path -m beg /gget/ }
    
listen redis__gerontes
    mode tcp
    option tcplog
    no log
    bind 127.0.0.1:6379
    server redis1 127.0.0.1:16379
    server redis2 127.0.0.1:26379
```
## init.lua:
```
local gerontes_config =  {
    servers = {
        redis1 = {
            type = 'start_time_sec',
            url = 'http://localhost:15021/stats/prometheus',
            selector = '^redis_start_time_seconds%s+([^%s]+)$',
            weight = 1
        },
        redis2 = {
            type = 'start_time_sec',
            url = 'http://localhost:15022/stats/prometheus',
            selector = '^redis_start_time_seconds%s+([^%s]+)$',
            weight = 2
        }
    }
}

gerontes = require('gerontes')
gerontes.init(gerontes_config)
```
# Configuration