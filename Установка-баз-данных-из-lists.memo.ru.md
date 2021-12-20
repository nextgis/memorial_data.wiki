Скачать диск Мемориала 

Исходно был на рутрекере: 

Полное название: Мемориал - база данных "Жертвы политического террора в СССР" осень 2007 г. 2614978 записей [2007]

["Жертвы политического террора в СССР" осень 2007 г.](http://rutracker.org/forum/viewtopic.php?t=1185307). На рутрекере больше недоступен, раздел на форуме удален.

Ссылка на web.archive (2015): http://web.archive.org/web/20151010165136/http://rutracker.org/forum/viewtopic.php?t=1185307

Альтернативные мест для скачивания диска

1. Без торрентов (облако mail.ru)

http://wiki.svrt.ru/%D0%9C%D0%B5%D0%BC%D0%BE%D1%80%D0%B8%D0%B0%D0%BB_-_%D0%B1%D0%B0%D0%B7%D0%B0_%D1%80%D0%B5%D0%BF%D1%80%D0%B5%D1%81%D1%81%D0%B8%D0%B9

2. Прямая ссылка на архив с диском целиком

https://m-d.me/data/memoria-disk-2007l.7z

Установить

Скачать [MySQL Community Server 5.6.19](http://dev.mysql.com/get/Downloads/MySQLInstaller/mysql-installer-web-community-5.6.19.0.msi)

- Не выключайте 'Enable TCP/IP Networking'
- Create MySQL User with DB Admin rights

Перейти в папку: C:\ProgramData\MySQL\MySQL Server 5.6\data\

Создать подпапку: memo-persons

Положить туда файлы из папки persons из папки куда был установлен диск: db.opt, persons.frm, persons.MYD, persons.MYI

Перезапустить сервер

Нажать обновить в группе SCHEMAS

![](http://m-d.me/img/ss/20140629-g45-38kb.jpg)

Повторить для books

Создать подпапку: memo-books

Положить туда файлы из папки books из папки куда был установлен диск: *.frm, *.MYD, *.MYI

Про конвертацию баз в, например, CSV см. [тут](https://github.com/nextgis/memorial-data/wiki/%D0%9A%D0%BE%D0%BD%D0%B2%D0%B5%D1%80%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%B1%D0%B0%D0%B7-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)