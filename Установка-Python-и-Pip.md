### Установка Python и Pip

Pip является менеджером пакетов для Python. Именно с помощью него обычно устанавливаются модули/библиотеки для разработки в виде пакетов. 
В Windows Pip можно установить через стандартный установщик Python. В Ubuntu Pip ставится отдельно.


## Для ОС Windows

### Установка Python и Pip в Windows

Для windows заходим на [на официальную страницу загрузки](https://www.python.org/downloads/), где затем переходим на страницу загрузки определенной версии Python. К примеру, [Python 3.9](https://www.python.org/downloads/release/python-390a3/)

Далее в таблице с файлами выбираем "Windows x86-64 executable installer" для 64-битной системы или "Windows x86 executable installer" для 32-битной. И запускаем скачанный установщик, например, для версии Python 3.9.0a3 он называется `python-3.9.0a3-amd64.exe`.

Во время установки ставим галочку возле `Add Python 3.x to PATH` и нажимаем `Install Now`

![alt](https://i.ibb.co/tcTsZ4W/0armuxhk8kj-oiqpltvjkb0-8me.png)


## Для ОС Linux (Ubuntu)

В Ubuntu установить Python 3 можно через терминал. Запускаем его и вводим команду установки. Вторая команда выводит версию Python.

```
sudo apt install python3-minimal
python3 -V
```
Далее устанавливаем Pip и обновляем его. После обновления необходимо перезапустить текущую сессию (или перезагрузить компьютер), иначе возникнет ошибка во время вызова Pip.

```
sudo apt install python3-pip
pip3 install --user --upgrade pip
```


