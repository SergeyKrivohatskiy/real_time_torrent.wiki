
## Название проекта
Real time torrent

## Команда
Максим Москвитин

Сергей Кривохатский

## Основная идея проекта
Модификация торрент клиента, которая позволяет использовать файлы до их полной загрузки.
Проект состоит из FUSE виртуальной файловой системы для отслеживания обращений к файлам и модификации торрент клиента, которая загружает запрашиваемые части.

## Желаемый функционал
* Дублирующая виртуальная файловая система
* Перехват чтений
* Работающий торрент клиент на основе готового(например deluge)
* Соединение VFS с торрент клиентом

## Установка и использование
1. Ставим libtorrent [отсюда](https://drive.google.com/open?id=0BzPKzVS9yva1WEpLbmxrYjJNT28&authuser=0) (исправленная версия пакета, другие источники содержат критическую для нашего проекта ошибку)
2. Ставим [deluge](http://dev.deluge-torrent.org/wiki/Download)
3. Собираем [виртуальную файловую систему](https://github.com/SergeyKrivohatskiy/real_time_torrent/tree/master/fuse_callbacks) (follow instruction, ignore python demo)
4. Запускаем vfs - `run.sh [source_folder] [destination_folder]`. source_folder - директория в которую загружаются торренты, destination_folder - директория из которой можно будет использовать файлы до их загрузки
5. Ставим и запускаем наш [плагин](https://drive.google.com/file/d/0BzPKzVS9yva1Y3VWaDQzaDExa3c/view?usp=sharing) для deluge
6. Use it.
