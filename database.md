База данных состоит из следующих основных элементов [[файловой системы|file system]] со [[стандартной структурой|data file structure]]:

[[таблица|database table]] [[Scheme_system|database Scheme_system]], содержащая [[имя|database name]] базы данных, имя [[родительской базы данных|database Scheme_system parent]], [[кодовая страница|database codepage default]] для [[таблиц|database table]] данных выбранной [[схемы|database scema]], последний использованный [[номер кортежа|database tuple last identifier ]] в базе данных;

[[таблица|database table]] [[Scheme_list|database Scheme_list]], содержащая ссылки на другие базы данных;

[[таблица|database table]] [[Scheme_meta|database Scheme_meta]], содержащая описание [[таблиц|database table]] и [[полей таблиц|database field]];

[[таблица|database table]] [[Scheme_users|database Scheme_users]], содержащая список пользователей базы данных;

[[таблица|database table]] [[Scheme_right|database Scheme_right]], содержащая список [[прав|database right]] прав пользователя на объекты [[схемы|database Schema_system]];

[[таблица|database table]] [[Scheme_references|database Scheme_references]] внутренних связей между [[полями|datavase field]] типа [[кортеж|database field tuple]];

[[таблица|database table]] [[External_references|database External_references]] внешних связей между [[полями|datavase field]] типа [[кортеж|database field tuple]]
 