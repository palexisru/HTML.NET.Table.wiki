База данных состоит из следующих основных элементов [[файловой системы|file system]] со [[стандартной структурой|db scheme]]:

[[таблица|database table]] [[Scheme_system|dbs Scheme_system]], содержащая [[имя схемы|dbs name]] базы данных, имя [[родительской базы данных|dbsm parent]], [[кодовая страница|dbs codepage default]] для [[таблиц|dbs table]] данных выбранной [[схемы|db scheme]], последний использованный [[номер кортежа|dbsm primary]] в [[базе данных|database]];

[[таблица|database table]] [[Scheme_list|dbs Scheme_list]], содержащая ссылки на другие базы данных;

[[таблица|database table]] [[Scheme_meta|dbs Scheme_meta]], содержащая описание [[таблиц|database table]] и [[полей таблиц|database field]];

[[таблица|database table]] [[Scheme_users|dbs Scheme_users]], содержащая список пользователей базы данных;

[[таблица|database table]] [[Scheme_right|dbs Scheme_right]], содержащая список [[прав|database right]] прав пользователя на объекты [[схемы|db scheme]];

[[таблица|database table]] [[Scheme_references|database Scheme_references]] внутренних связей между [[полями|datavase field]] типа [[кортеж|database field tuple]];

[[таблица|database table]] [[External_references|database External_references]] внешних связей между [[полями|datavase field]] типа [[кортеж|database field tuple]]
 