

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) GetColumnName - Считать имя колонки таблицы из базы данных | Scroll [ [ [ ](getcolumnnamew.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](freestatement.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](gettablecolumnname_example.md)

Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksGetColumnName](ksdatabaseobject_ksgetcolumnname.md).

Синтаксис:

int GetColumnName (reference db,

char * tableName,

char * columnName,

int size,

unsigned char firstOrNext);

Входные параметры:

| db | \- указатель на базу данных, |
| --- | --- |
| tableName | \- ODBC - имя таблицы, текстовая БД - имя файла, |
| size | \- размер буфера, |
| firstOrNext | \- признак колонки: F - первая колонка, N - следующая колонка. |
  
Выходной параметр:

| columnName | \- имя колонки. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- если в указанной базе еще существуют несчитанные имена колонок таблиц, |
| --- | --- |
| 0 | \- если все имена колонок таблиц считаны. |
  
Примечание.

При использовании Unicode следует использовать функцию [GetColumnNameW](getcolumnnamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |