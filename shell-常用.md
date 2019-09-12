## 获取日期

```
for i in $(seq 23 29);
do 
	d=$(date -d"-$i days" +%F);
	echo $d; 
	sh xx.sh $d;
done
```

## 排序&去重
```
`sort -u` 去重，作用于全局
`uniq` 去重，仅作用于相邻行
`uniq | sort` 等同于 `sort -u`
```