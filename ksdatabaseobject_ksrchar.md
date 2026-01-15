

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


| [API интерфейсов. Версия 5](ag57940.md) > [База данных (Интерфейс ksDataBaseObject) ](ksdatabaseobject.md) > [ksDataBaseObject - методы ](ksdatabaseobject_methods.md) ksRChar - Определить в отношении строковое поле | Scroll [ [ [ ](ksdatabaseobject_ksrcharw.md "К следующему разделу")](ksdatabaseobject_methods.md "На уровень выше")](ksdatabaseobject_ksopentextfile.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdatabaseobject.md)

Аналог данного метода при использовании API экспортных функций - [RChar](rchar.md).

Синтаксис Automation:

long ksRChar (BSTR name,

long size,

long type);

Входные параметры:

| name | \- имя колонки таблицы, |
| --- | --- |
| size | \- размер буфера, |
| type | \- тип данных, хранящихся в БД (действительно для ODBC-баз). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Параметр name действителен при работе с текстовой базой данных.

Параметр type имеет смысл только для баз данных, связанных через ODBC, и описывает действительный тип колонки базы данных, с которой будет связано поле при выполнении операции [ksDataBaseObject::ksDoStatement](ksdatabaseobject_ksdostatement.md). Это позволяет получать строковое представление записи произвольного типа. Описания типов для ODBC хранятся в файле SQL.h, который поставляется вместе с модулями ODBC.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |