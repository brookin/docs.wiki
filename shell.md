# alias 

```
# 显示文件全路径
alias lf="ls -d $(pwd)/*"
```

# linux 命令行快捷键

> refer: https://github.com/hokein/Wiki/wiki/Bash-Shell%E5%B8%B8%E7%94%A8%E5%BF%AB%E6%8D%B7%E9%94%AE

## 移动光标

```
ctrl+b: 前移一个字符(backward)
ctrl+f: 后移一个字符(forward)
alt+b: 前移一个单词
alt+f: 后移一个单词
ctrl+a: 移到行首（a是首字母）
ctrl+e: 移到行尾（end）
ctrl+xx: 行首到当前光标替换
ctrl+u: 清除剪切光标之前的内容
```

## 编辑命令

```
alt+.: 粘帖最后一次命令最后的参数（通常用于mkdir long-long-dir后, cd配合着alt+.）
alt+d: 删除当前光标到临近右边单词开始(delete)
ctrl+u: 删除光标左边所有
ctrl+h: 删除光标前一个字符（相当于backspace）
ctrl+d: 删除光标后一个字符（相当于delete）
ctrl+w: 删除当前光标到临近左边单词结束(word)
ctrl+k: 删除光标右边所有
ctrl+y: 粘贴刚才所删除的字符
ctrl+l: 清屏
ctrl+shift+c: 复制（相当于鼠标左键拖拽）
ctrl+shift+v: 粘贴（相当于鼠标中键）
```

## 其它

```
ctrl+n: 下一条命令
ctrl+p: 上一条命令
alt+n: 下一条命令（例如输入ls, 然后按'alt+n', 就会找到历史记录下的ls命令）
alt+p: 上一条命令（跟alt+n相似）
shift+PageUp: 向上翻页
shift+PageDown: 向下翻页
ctrl+r: 进入历史查找命令记录， 输入关键字。 多次按返回下一个匹配项
zsh
d: 列出以前的打开的命令
j: jump到以前某个目录，模糊匹配
!!: 重复执行最后一条命令
```

# Vim

## 移动光标

```
b: 向前移动一个单词
w: 向后移动一个单词
```

## 删除

```
dw: 从当前光标开始删除到下一个单词头
de: 从当前光标开始删除到单词尾
```
# basic

## 获取日期

```
for i in $(seq 23 29);
do 
	d=$(date -d"-$i days" +%F);
	echo $d; 
	sh xx.sh $d;
done
```

### 获取指定日期
```
$ echo $(date -d "-7 days" +%F)
2019-08-15
$ echo $(date -d "20080809 -7 days" +%F)
2008-08-02
```


## 排序&去重

`sort -u` 去重，作用于全局

`uniq` 去重，仅作用于相邻行

`uniq | sort` 等同于 `sort -u`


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