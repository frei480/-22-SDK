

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров атрибутов ](bk1733500.md) AttributeType - Структура параметров типа табличного атрибута | Scroll [ [ [ ](structksattributetype.md "К следующему разделу")](bk1733500.md "На уровень выше")](structksattributew.md "К предыдущему разделу") |
| --- | --- |
  
| char | header [80] | заголовoк-комментарий типа, |
| --- | --- | --- |
| unsigned int | rowsCount | количество строк в таблице, |
| unsigned char | flagVisible | флаг видимости атрибута в таблице: (0 - невидимый, 1 - видимый), |
| char | password[10] | пароль, если не пустая строка - защищает от несанкционированного изменения типа, |
| reference | columns | массив неопределенной длины информации о столбцах. |
  
Примечания:

1\. Эта структура и использующая ее функция [CreateAttrType](createattrtype.md) устарели. Рекомендуется вместо них использовать структуру [ksAttributeType](structksattributetype.md) и функцию [ksCreateAttrType](kscreateattrtype.md).

2\. Массив columns содержит структуры параметров столбцов [ColumnInfo.](structcolumninfo.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |