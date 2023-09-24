# function

## regexp_replace

忽略大小写：添加 "(?i)" 前缀

`(?i)` case insensitive mode

示例

    SELECT regexp_replace("Hello World", "(?i)hello", "Hi");

输出

    Hi World

注意："(?i)hello" 是对 "hello" 全部忽略大小写，不是只针对 "h"