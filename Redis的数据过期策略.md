## Redis设置过期的方式
`
expire ${key} ${seconds}
expireat ${key} ${timestamp}
pexpire ${key} ${milliSeconds}
pexpireat ${key} ${milliseconds-timestamp}

setex ${key} ${seconds} ${value} — 字符串独有方式

persist ${key} — 去掉过期
ttl ${key} — 查看剩余时间

`