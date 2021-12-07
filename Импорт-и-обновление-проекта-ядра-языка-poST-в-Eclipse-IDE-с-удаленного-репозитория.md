## Импорт проекта ядра языка poST в Eclipse IDE с удаленного репозитория
1. Скачать и установить [Eclipse](https://eclipse.org/downloads/) (можно сразу установить версию Eclipse IDE for Java and DSL Developers).
2. Из меню Eclipse "Help" -> "Eclipse Marketplace..." установить / обновить:\
  2.1. Eclipse Xtext\
  2.2. Eclipse PDE (Plug-in Development Environment)
3. Скопировать ссылку на скачивание репозитория через протокол HTTPS:\
   `https://github.com/v-bashev/post_core.git`
4. В пустом Eclipse Workspace открыть меню: "File" -> "Import..." -> "Git" -> "Projects from Git" -> "Clone URI" ->\
   Вставить скопированную ссылку -> "Next" -> Выбрать только ветку `main` (Опционально: выбрать директорию для сохранения) -> "Next" и следовать инструкции
5. После установки и сборки проекта открыть пакет: "su.nsk.iae.post/src/su.nsk.iae.post"\
   Нажать правой кнопкой мыши на файл "GeneratePoST.mwe2" -> "Run As" -> "MWE2 Workflow"
6. Готово

## Директория проекта ядра языка poST
Исходный код проекта хранится в отдельной директории (Для windows: `C:\Users\<user>\git\post_to_st`) вместе с `.git`, или в другой директории, выбранной в пункте 4.\
Локальная Eclipse Workspace не хранит исходный код проекта ядра языка poST, а только содержит ссылку на нужную директорию.\
В Eclipse Package Explorer проект ядра будет отображаться как обычный, со всеми зависимостями.

## Обновления проекта ядра языка poST в Eclipse IDE с удаленного репозитория
1. Открыть директорию с проектом ядра языка poST (смотрите [Директория проекта ядра языка poST](https://github.com/v-bashev/post_core/wiki/Import-and-Update-poST-core-project-in-the-Eclipse-IDE-(RUS)#Директория-проекта-ядра-языка-post))
2. Открыть любой GIT клиент или терминал
3. Проверить локальные файлы (Для терминала: `git status`). Сборка ядра может изменить индексированные файлы\
  3.1 Если есть изменения, которые вы не делали, сбросьте их (Для терминала: `git restore .`)
4. Обновить локальный репозиторий (Для терминала: `git pull`)
5. После обновления проекта открыть пакет: "su.nsk.iae.post/src/su.nsk.iae.post"\
   Нажать правой кнопкой мыши на файл "GeneratePoST.mwe2" -> "Run As" -> "MWE2 Workflow"
6. Готово