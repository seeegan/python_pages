## REPL

`REPL` - это интерактивная оболочка

Запустим:
```shell
python3.14
```

Ты увидишь приглашение `>>>`. Это и есть `REPL` (Read-Eval-Print-Loop - цикл "прочитай-вычисли-напечатай"). Он читает строку, вычисляет, печатает результат, повторяет.
![](pages/attachments/Pasted%20image%2020261227113853.png)

Можем немного "потыкаться" в `REPL` :
```python
>>> 2 + 2
4
>>> "hello" + "world"
helloworld
>>> "hello" + " " + "world"
hello world
>>> exit()
```
`exit()` или `Ctrl + D` - выход. `REPL` удобен для быстрой проверки идей, но код в нём не сохраняется.

## Первая программа - файл `.py`

`REPL`  не сохраняет код. Программа - это файл с расширением `.py`. Попробуем создать:
```shell
cat <<EOF > hello.py
print("Hello, Sergey!")
EOF
python3.14 hello.py
```
`print()` - встроенная функция, выводит в `stdout`(`fd1`).

Также мы можем перенаправлять результат выполнения программы в файл:
```shell
python3.14 hello.py > python_output.txt
cat python_output.txt
```
![](pages/attachments/Pasted%20image%2020261228112417.png)

Так же можем выводить и ошибки `python` при выполнении кода в отдельный файл, сломаем синтаксис кода и направим поток ошибок в файл `python_error.txt`:
```shell
cat <<EOF > hello.py
print("Hello, Sergey!
EOF
python3.14 hello.py 2> python_error.txt
cat python_error.txt
```
![](pages/attachments/Pasted%20image%2020261228113012.png)


Также есть возможность выполнять код `python` без файла и при этом не заходя в `REPL`:
```shell
python3.14 -c 'print("Hello World!)'
```
`-с` (cmd - command) - выполнить команду из строки, без файла
![](pages/attachments/Pasted%20image%2020261228113424.png)


## Переменные и типы

В `python` переменная - это имя, привязанное к объекту. Тип определяется автоматически:
```python
x = 42      # int - целое число
y = 3.14    # float - число с плавающей точкой
s = "text"  # str - строка
b = True    # bool - логическое
```

В `python` есть встроенная функция `type()` которая возвращает тип заданной переменной:
```shell
python3.14 -c 'x=1; b="text"; c=3.14; print(type(x)); print (type(b)); print(type(c))'
```
![](pages/attachments/Pasted%20image%2020261228114735.png)
Как видим, `python` вывел нам тип всех трёх переменных.

В `vscode` эта строка выглядела бы следующим образом:
```python
x = 1
b = "text"
c = 3.14

print(type(x))
print(type(b))
print(type(c))
```

```shell
cat <<EOF > variables.py
x = 1
b = "text"
c = 3.14

print(type(x))
print(type(b))
print(type(c))
EOF
python3.14 variables.py
```
![](pages/attachments/Pasted%20image%2020261228115058.png)
Вывод абсолютно такой же. Главное просто понять что `python` - это такая же программа как и любая другая, в неё передаётся аргумент (файл) или флаг с командной, и он выполняет нам то что мы ему скажем.

Конечно, дальше пойдут большие и непонятные конструкции, но у них суть тоже не будет меняться, сложность будет внутри кода, но сам `python` просто принимает аргумент в виде файла или команды через флаг `-c` и выполняет что указанно в аргументе.

Ещё про переменные, в `python` динамическая типизация, а значит если мы перезапишем тип переменной то и `type()` нам вернёт уже другой тип:
```shell
cat <<EOF > variables.py
a = 1
print(type(a))
a = "text"
print(type(a))
EOF
python3.14 variables.py
```
![](pages/attachments/Pasted%20image%2020261228115538.png)
Как видите, тип переменной поменялся, так как мы его перезаписали.



