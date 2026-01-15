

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


| [API интерфейсов. Версия 5](ag57940.md) > [База данных (Интерфейс ksDataBaseObject) ](ksdatabaseobject.md) > [ksDataBaseObject - методы ](ksdatabaseobject_methods.md) ksGetColumnName - Считать имя колонки таблицы из базы данных | Scroll [ [ [ ](ksdatabaseobject_ksgettablename.md "К следующему разделу")](ksdatabaseobject_methods.md "На уровень выше")](ksdatabaseobject_ksfreestatement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdatabaseobject.md)

Аналог данного метода при использовании API экспортных функций - [GetColumnName](getcolumnname.md).

Синтаксис Automation:

BSTR ksGetColumnName (long db,

BSTR tableName,

long* res,

BSTR firstOrNext);

Входные параметры:

| db | \- указатель на объект БД, |
| --- | --- |
| tableName | \- ODBC - имя таблицы, текстовая БД - имя файла, |
| firstOrNext | \- признак колонки: F - первая колонка, N - следующая колонка. |
  
Выходной параметр:

| res | \- результат работы: 1 - если в указанной таблице или базе еще существуют несчитанные имена колонок, 0 - если все имена колонок считаны. |
| --- | --- |
  
Возвращаемое значение:

|  | имя колонки. |
| --- | --- |
  
Примечание:

Для текстовых БД возвращаются номера колонок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |