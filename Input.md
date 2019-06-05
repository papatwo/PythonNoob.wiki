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
print(lines)
```