# function

## row_number()

介绍

按照某个字段分组，取每个分组中最新的N条数据
https://www.cnblogs.com/cc11001100/p/8978279.html

在使用 row_number() over()函数时候，over()里头的分组以及排序的执行晚于 where group by  order by 的执行。
partition by 用于给结果集分组，如果没有指定那么它把整个结果集作为一个分组，它和聚合函数不同的地方在于它能够返回一个分组中的多条记录，而聚合函数一般只有一个反映统计值的记录。

给数据编号

```sql
select 
id,
name,
age,
salary,
row_number() over(order by salary desc) rn
from TEST_TBL t
```


删除重复数据 

```sql
SELECT t.advertId, t.exposureNum
FROM (
       SELECT advertId,
              exposureNum,
              ROW_NUMBER() OVER (PARTITION BY advertId ORDER BY addTime DESC) AS rn
       FROM TEST_TBL
       WHERE ftype = 2
) t
WHERE t.rn = 1
```

## regexp_replace

忽略大小写：添加 "(?i)" 前缀

`(?i)` case insensitive mode

示例

    SELECT regexp_replace("Hello World", "(?i)hello", "Hi");

输出

    Hi World

注意："(?i)hello" 是对 "hello" 全部忽略大小写，不是只针对 "h"