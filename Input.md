python Input
```python
words = input("请输入内容(单独输入':w'保存退出):")
while words != ':w':
    line = lines.append(words)
    words = input()
    print(lines)
```

sys.stdin Input
```python
import sys
lines = []
for l in sys.stdin: # 每回车一次是一行，一行内可以有很多input
    lines.append(l.strip('\r\n')) # CTRL D结束input
    # lines.append(l) # 会带有\n
print(lines)
```
```python
input:
4 4 1 2
1
2
1 3
1 2

>>>['4 4 1 2','1','2','1 3','1 2'] # 有strip
['4 4 1 2\n','1\n','2\n','1 3\n','1 2\n'] # 没有strip
```
> python中使用sys.stdin.readline()可以实现标准输入，注意默认输入的是字符串（注意这里的strip('\n')表示以\n分隔，否则输出是“字符串+\n”的形式 ），如果是int，float类型则需要强制转换。
如果是多个输入，strip()默认是以空格分隔，返回的是一个包含多个字符串的list，如果要强制转换成int等类型，可以调用map()函数。https://blog.csdn.net/mishi_zcf/article/details/52486974 

`input()`和`sys.stdin`的区别在于前者可以直接输入说明文字
```python
input("please input something")
```


