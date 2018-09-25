1. 输出
print() - python3

1)同行打印
for i in range(0, 5):
    print('*', end=' ') #python3
    #print '*',         #python2

2. 输入
input() - python3， 输入会转换为字符串

3. 变量
    1）变量名前不需要写变量类型
    2）大小写敏感
    3）

4. bool
True/False
not/and/or

5. if
if 条件：
    执行语句

6. 注释
#

7. while
while 条件：
    循环执行语句

8. 引入模块的方法
from 模块名 import 方法名
例：from random import randint
randint(5,10) - 从（5,6,7,8,9,10）中产生一个随机数

9. for
for n in range(a, b): #从a循环到b-1
    print(n)

10. 类型转换
int('123')==123    #将字符串‘123’转换成整型123
float('3.3')==3.3  #将字符串‘3.3’转换成浮点型3.3
str(123)=='123'    #将整型123转换成字符串‘123’
bool(0)==False     #将整型0转换成bool型