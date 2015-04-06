База данных состоит из следующих основных элементов [[файловой системы|file system]] со [[стандартной структурой|db scheme]]:

[[таблица|database table]] [[Scheme_system|dbs Scheme_system]], содержащая  
[[имя схемы|dbs name]] базы данных,  
имя [[родительской схемы|dbss parent]],  
[[кодовая страница|dbss codepage]] для [[таблиц|dbs table]] данных выбранной [[схемы|db scheme]],  
последний использованный [[номер кортежа|dbsm primary]] в [[схеме|db scheme]];

[[таблица|database table]] [[Scheme_list|dbs Scheme_list]], содержащая ссылки на другие базы данных с колонками  
[[имя|db name]] [[внешней схемы|dbs name]]  
[[путь к схеме]] в [[файловой системе|fs path]];

[[таблица|database table]] [[Scheme_meta|dbs Scheme_meta]], содержащая описание   
[[таблиц|database table]] и  
[[полей таблиц|database field]];


[[таблица|database table]] [[Scheme_references|database Scheme_references]] внутренних связей между [[полями|datavase field]] типа [[кортеж|database field tuple]];

[[таблица|dbs table]] [[External_references|database External_references]] внешних связей  
между [[полями|dbt field]] типа [[кортеж|dbtf tuple]]
 
[[таблица|dbs table]] [[Scheme_users|dbs Scheme_users]], содержащая список [[пользователей|db user]] базы данных;

[[таблица|dbs table]] [[Scheme_right|dbs Scheme_right]], содержащая список [[прав|dbur right]] прав пользователя на объекты [[схемы|db scheme]]; 
