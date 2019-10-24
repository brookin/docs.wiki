## date

获取指定日期
```
$ echo $(date -d "-7 days" +%F)
2019-08-15
$ echo $(date -d "20080809 -7 days" +%F)
2008-08-02
```

## 删除空行
方法1：
```
sed '/^$/d' test.txt
```

方法2：tr 只接受标准输入
```
cat test.txt | tr -s "\n"
```

方法3： vi 末行模式下执行
```
# 删除空行
:g/^$/d
# 删除空行以及只有空格的行
:g/^\s*$/d
```

方法4：
```
awk '/^[^$]/ {print $0}' test.txt
```