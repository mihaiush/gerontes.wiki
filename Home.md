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
## gerontes
Gerontes configuration is a LUA table with the following sections:
* params, list, configuration parameters
* servers, table, servers to check
* net, table, network endpoints to check

### params
```
params = {
    PARAMETER_NAME = PARAMETER_VALUE, 
    ...
}
```
|Name|Description|Default|
|---|---|---|
|`sleep`|time to sleep between two checks (sec)|`0.3`|
|`timeout_tcp`|timeout for tcp connect (sec), used by net checks|`sleep`|
|`timeout_http`|timeout fro http client (sec), used by server checks|`5 * sleep`|
|`fail_multiplier`|how much to increase the sleep time for failed checks|`10`|
|`fail_soft_net`|after how many failures to consider a net check failed|`10`|
|`fail_soft_server`|after how many failures to consider a server check failed|`3`|

### servers
```
servers = { 
    LABEL = {
        PARAMETER_NAME = PARAMETER_VALUE, 
        ...
    }
    ...
}
```
The labels are server names from haproxy config.
|Name|Description||
|---|---|---|
|`type`|How to evaluate data colected from server|`up_time_sec`, uptime in seconds|
|||`start_time_sec`, server start unixtime|
|||`precalc`, an already calculated value collected from a `get` gerontes endpoint, all the other parameters except `url` are ignored|
|`url`|URL to connect to get server info||
|`selector`|LUA pattern. Result of `url` call is evaluated line by line using `selector` and the result of first match is processed according to `type`|
|`weight`|Integer `0..99`. Used to differentiate servers with the same age|Default `0`|  