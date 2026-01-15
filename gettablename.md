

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) GetTableName - Считать имя таблицы из базы данных | Scroll [ [ [ ](gettablenamew.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](getcolumnnamew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](gettablecolumnname_example.md)

Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksGetTableName](ksdatabaseobject_ksgettablename.md).

Синтаксис:

int GetTableName (reference db,

char * tableName,

int size,

unsigned char firstOrNext);

Входные параметры:

| db | \- указатель на объект БД, |
| --- | --- |
| firstOrNext | \- признак таблицы: F - первая таблица, N - следующая таблица, |
| size | \- размер буфера. |
  
Выходной параметр:

| tableName | \- имя таблицы. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- если в указанной базе еще существуют несчитанные имена таблиц, |
| --- | --- |
| 0 | \- если все имена таблиц считаны. |
  
Примечание.

При использовании Unicode следует использовать функцию [GetTableNameW](gettablenamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |