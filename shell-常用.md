## 获取日期

```
for i in $(seq 23 29);
do 
	d=$(date -d"-$i days" +%F);
	echo $d; 
	sh xx.sh $d;
done
```