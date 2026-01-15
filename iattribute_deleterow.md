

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttribute ](iattribute.md) > [IAttribute - методы ](iattribute_methods.md) DeleteRow - Удалить строку табличного атрибута неопределенной длины | Scroll [ [ [ ](iattribute_getkeysinfo.md "К следующему разделу")](iattribute_methods.md "На уровень выше")](iattribute_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattribute.md)

Синтаксис Automation:

BOOL DeleteRow( BSTR Password,

long RowNumb );

Синтаксис COM:

HRESULT DeleteRow( BSTR Password,

long RowNumb,

BOOL * Result );

Входные параметры:

| Password | \- пароль, |
| --- | --- |
| RowNumb | \- номер удаляемой строки. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет удалить строку из таблицы атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |