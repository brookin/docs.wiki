## date

获取指定日期
```
$ echo $(date -d "-7 days" +%F)
2019-08-15
$ echo $(date -d "20080809 -7 days" +%F)
2008-08-02
```