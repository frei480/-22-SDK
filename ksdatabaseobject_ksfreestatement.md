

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


| [API интерфейсов. Версия 5](ag57940.md) > [База данных (Интерфейс ksDataBaseObject) ](ksdatabaseobject.md) > [ksDataBaseObject - методы ](ksdatabaseobject_methods.md) ksFreeStatement - Освободить отношения | Scroll [ [ [ ](ksdatabaseobject_ksgetcolumnname.md "К следующему разделу")](ksdatabaseobject_methods.md "На уровень выше")](ksdatabaseobject_ksendrelation.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdatabaseobject.md)

Аналог данного метода при использовании API экспортных функций - [FreeStatement](freestatement.md).

Синтаксис Automation:

long ksFreeStatement (long db, long r, long fOption);

Входные параметры:

| db | \- указатель на объект БД, |
| --- | --- |
| r | \- указатель на отношение, |
| fOption | \- тип освобождения. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Происходит освобождение памяти, отведенной для буфера записи функцией [ksDataBaseObject::ksRelation](ksdatabaseobject_ksrelation.md).

Параметр fOption имеет значение при работе через ODBC-интерфейс и означает тип освобождения (описан в помощи модуля ODBC).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |