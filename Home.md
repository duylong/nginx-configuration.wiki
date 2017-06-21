This page contains information on [nginx](http://nginx.org/)’s log formatting as well as some pointers on how to transform [Apache HTTP Server](https://httpd.apache.org/) (httpd) [custom log formats](http://httpd.apache.org/docs/current/mod/mod_log_config.html) to nginx log formats.

Another interesting resource is the [nginx admin guide: logging and monitoring](https://www.nginx.com/resources/admin-guide/logging-and-monitoring/).

## Error Log
The [**error log**](http://nginx.org/en/docs/ngx_core_module.html#error_log) of nginx is built-in and its format cannot be customized in the user’s configuration. This differs from httpd where users are able to customize the format via the [`ErrorLogFormat` directive](https://httpd.apache.org/docs/current/de/mod/core.html#errorlogformat). The reason for this is not documented, however, all log entries have a few things in common:

```
$time [$level] $pid#$tid: *$cid $formatted_message
```

Each log entry starts with a date and time (`$time`) in the format `Y/m/d h:m:s` followed by one of the [error log severity levels](http://nginx.org/en/docs/ngx_core_module.html#error_log) (`$level`) in square brackets which follow the [_syslog_ standard](https://en.wikipedia.org/wiki/Syslog#Severity_level) ([RFC 5424](https://tools.ietf.org/html/rfc5424)). The lowest level (_debug_) is only available if nginx was built with the `--debug` option enabled. More information is available at the [debugging log documentation page](http://nginx.org/en/docs/debugging_log.html).

The `$pid` is the process identifier and the `$tid` the thread identifier of the instance that logged the message. It is followed by the `$cid` which is the [global connection counter](https://github.com/nginx/nginx/blob/master/src/event/ngx_event.c#L47-L48) value.

The `$formatted_message` is free text that the nginx developer enter in the call to [`ngx_log_error`](https://github.com/nginx/nginx/blob/master/src/core/ngx_log.c#L215-L226). These messages are usually not parsed and should be simply logged as is.

## Access Log
The [**access log**](http://nginx.org/en/docs/http/ngx_http_log_module.html#access_log), in contrast to the error log, can be customized. The very common _combined_ log format is already predefined an built-in and it is the default format for all of nginx’s access log entries.

```
$remote_addr - $remote_user [$time_local] "$request" $status $body_bytes_sent "$http_referer" "$http_user_agent"
```

Note that nginx has no support for [IDENT](https://en.wikipedia.org/wiki/Ident_protocol) ([RFC 1413](https://www.ietf.org/rfc/rfc1413.txt)) and always uses `-` directly. IDENT is considered legacy and httpd defaults to [not using it by default](http://httpd.apache.org/docs/current/mod/mod_ident.html) as well.

## Rewrite Log
The [**rewrite log**](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite_log) is a special logger that is available with the [`ngx_http_rewrite_module` module](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html) (or in debug builds with the _debug_ log level active). All rewrites are written to the error log on severity level notice if activated. There is no ability to redirect the log entries to a dedicated file other than setting up a dedicated error log for severity level notice, which of course contains any message of that level afterwards. However, there are [not many of those entries in a default nginx build](http://lxr.nginx.org/search?_filestring=&_string=ngx_log_error\%28NGX_LOG_NOTICE&_casesensitive=1).

### Format
Logging of these entries happens in [`ngx_http_script.c`](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_script.c). All possible log entries are described in the next sections. The variables in the examples correspond to the [embedded variables of nginx](http://nginx.org/en/docs/http/ngx_http_core_module.html#variables) or were explained in one of the previous sections of this document. All other variables are prefixed with an underscore and will be explained.

#### Regular Expression Matches
Will be logged in the following format:<sup>[ref](http://lxr.nginx.org/source/src/http/ngx_http_script.c#0970)</sup>
```
$time [$level] $pid#$tid *$cid "$_regex" matches "$uri", client: $remote_addr, server: $server_name, request: "$request", host: "$host"
```

The `$_regex` variable contains the regular expression from a location block that actually matched the requested URI which is stored in `$uri`.

#### Rewritten Redirects
Will be logged in the following format:<sup>[ref](http://lxr.nginx.org/source/src/http/ngx_http_script.c#1101)</sup>
```
$time [$level] $pid#$tid *$cid rewritten redirect: "$uri", client: $remote_addr, server: $server_name, request: "$request", host: "$host"
```

#### Rewritten Data
**Rewritten data** refers to [`rewrite` directives](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite) that are encountered inline, e.g.:

```
location ~ ^/hello-world {
    rewrite ^(/hello-)world(.*) $1foo$2 last;
}
```

They will be logged in the following format:<sup>[ref](http://lxr.nginx.org/source/src/http/ngx_http_script.c#1144)/sup>
```
$time [$level] $pid#$tid *$cid rewritten data: "$uri", args: "$args", client: $remote_addr, server: $server_name, request: "$request", host: "$host"
```

### httpd to nginx
| httpd<sup>[ref](https://httpd.apache.org/docs/current/mod/mod_log_config.html#formats)</sup> | nginx<sup>[ref](http://nginx.org/en/docs/http/ngx_http_core_module.html#variables)</sup> | Comment |
| ---: | :--- | :--- |
| `%a` | [`$remote_addr`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_remote_addr) | |
| `%{c}a` | _?_ | |
| `%A` | [`$server_addr`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_server_addr) | |
| `%B` | [`$body_bytes_sent`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_body_bytes_sent) | |
| `%b` | — | Not available. |
| `%{VARNAME}C` | _?_ | |
| `%D` | [`$request_time`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_request_time) | |
| `%{VARNAME}e` | — | Environment variables are not accessible via default nginx. |
| `%f` | _?_ | |
| `%h` | [`$remote_addr`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_remote_addr) | Best available equivalent. |
| `%H` | _?_ | |
| `%{VARNAME}i` | [`$http_*`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_http_) | |
| `%k` | _?_ | |
| `%l` | — | Not available. |
| `%L` | _?_ | |
| `%m` | _?_ | |
| `%{VARNAME}n` | — | Directly available under the variable’s name, e.g. `set $name 'value';` is available as `$name`. |
| `%{VARNAME}o` | _?_ | |
| `%p` | _?_ | |
| `%{format}p` | _?_ | |
| `%P` | _?_ | |
| `%{format}P` | _?_ | |
| `%q` | _?_ | |
| `%r` | [`$request`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_request) | |
| `%R` | _?_ | |
| `%s` | [`$status`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_status) | |
| `%>s` | [`$status`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_status) | |
| `%t` | [`$time_local`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_time_local) | |
| `%{format}t` | _?_ | |
| `%{msec}t` | [`$msec`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_msec) | |
| `%T` | _?_ | |
| `%{UNIT}T` | _?_ | |
| `%u` | [`$remote_user`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_remote_user) | |
| `%U` | _?_ | |
| `%v` | [`$server_name`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_server_name) | |
| `%V` | [`$server_name`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_server_name) | |
| `%X` | _?_ | |
| `%{VARNAME}^ti` | _?_ | |
| `%{VARNAME}^to` | _?_ | |

| httpd<sup>[ref](https://httpd.apache.org/docs/current/mod/mod_logio.html)</sup> | nginx | Comment |
| ---: | :--- | :--- |
| `%I` | [`$request_length`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_request_length) | |
| `%O` | [`$bytes_sent`](http://nginx.org/en/docs/http/ngx_http_core_module.html#var_bytes_sent) | |
| `%S` | _?_ | |
| `%^FB` | _?_ | |

There are other special variables that are only available together with certain modules:

- [`$realip_remote_addr`](http://nginx.org/en/docs/http/ngx_http_realip_module.html#var_realip_remote_addr)