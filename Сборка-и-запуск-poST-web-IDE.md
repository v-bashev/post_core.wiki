## Информация
poST web IDE — облачное IDE, с поддержкой языка poST, основанное на платформе [Eclipse Theia](https://theia-ide.org).  
Eclipse Theia является готовой платформой web IDE (форк VS Code), для которой было реализовано расширения с поддержкой языка poST (расширение работает для файлов с расширение `.post`). Исходный код расширения написан на языке TypeScript. Сборка и запуск производится с помощью [Node.js](https://nodejs.org/en) и [Yarn](https://yarnpkg.com).

poST web IDE работает только на операционной системе Linux, в случае Windows предлагается использовать [WSL](https://learn.microsoft.com/ru-ru/windows/wsl/install).

Ссылка на исходные коды poST web IDE: https://github.com/v-bashev/post_ide

## Установка зависимостей poST web IDE
Для сборки **необходимо** установить следующие зависимости (с другими версиями не работает):
- java 11+
- node 10.x.x (e.g. 10.24.1)
- npm 6.x.x (e.g. 6.14.12)
- yarn 1.22.x (e.g. 1.22.17)

Java устанавливается любым доступным способом.  
Установка node (или Node.js), дополнительно само устанавливает npm (или Node Package Manager).  
Yarn устанавливается с помощью npm.  

К сожалению Node.js больше не поддерживает версию 10.x.x, но существует множество способов установить данную версию, например:
```bash
sudo apt update
sudo apt npm -y
npm install n -g
n 10.24.1
npm install --global yarn
```

## Сборка poST web IDE
Установите зависимости, описанные выше.  
Скачайте проект: https://github.com/v-bashev/post_ide  
В корне проекта необходимо вызвать следующую команду (в терминале Linux):  
```
yarn
```
Во время сборки используются другие зависимости по типу *make*, в случае проблем со сборкой установите зависимости описанные в ошибке

## Настройка запуска DSM на вашем компьютере
Для запуска DSM на вашем компьютере необходимо поправить конфигурационный файл:  
`dsm-wrapper\build\available-modules.json`.  
Измените `directory` на путь на своем компьютере до файла `dsm-wrapper\build\available-modules.json`.  

P.s. Изменение данного файла не требует переcборки poST web IDE  
P.s. P.s. Если вы используете WSL на Windows, то необходимо указать путь в формате WSL.  

## Запуск poST web IDE
```
cd browser-app
yarn run start --hostname <hostname> --port <port>
```

## Подключение DSM
1. Собрать DSM, следуя [инструкции](https://github.com/v-bashev/post_core/wiki/Создание-dsm-из-генератора).  
2. Собранный jar файл положить по пути: `dsm-wrapper\build\dsms`  
3. Добавить имя jar файла в `dsm-wrapper\build\available-modules.json`  
4. Готово, DSM сам автоматически запустится и подключится

P.s. Изменение данных файлов не требует переcборки poST web IDE 

## Docker
В корне проекта также присутствуют скрипы для сборки и запуска докер контейнеров, при необходимости можно использовать.
