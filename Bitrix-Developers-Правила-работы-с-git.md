# Основные правила ведения проекта через git
Каждая задача должна быть зафиксирована(отображаться) через систему контроля версий в коммите.

Ветка master должна отображать текущее состояние прод версии сайта

Файл .gitignore можно взять с \\192.168.1.2\developers\.gitignore

Если перенос не планируется сразу, необходимо создать branch и отписать в задаче в каком branch ведется выполнение работы.

Имя коммита создается по правилу: [#server_type#] - #description#. T:#id# , где #server_type# - тип сервера(DEV|PROD), #description# - кратное описание с большой буквы, #id# - ид задачи в planfix

**Например:** [DEV] - Fix bug top menu. T:223

## Основные комманды
* git status
* git add file1 file2 file3
* git commit -m"[#server_type#] - #description#. T:#id#"
* git add .
* git commit -am"[#server_type#] - #description#. T:#id#"
* git checkout -b #branch_name#
* git checkout master
* git branch
* git push origin master
* git pull origin master
* git head -- file1 file2

Больше можно узнать по ссылке [git](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5)

## Создание репозитория
Репозиторий создаеться через контейнер git, с правами gitmaster скриптом ~/git_repo.sh

Дальше на целевой машине делаеться команда git clone, и копируеться файл .gitignore

