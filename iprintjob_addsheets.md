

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [IPrintJob - методы ](iprintjob_methods.md) AddSheets - Добавить листы указанного документа | Scroll [ [ [ ](iprintjob_clear.md "К следующему разделу")](iprintjob_methods.md "На уровень выше")](iprintjob_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob.md)

Синтаксис Automation:

BOOL AddSheets( BSTR FileName,

VARIANT Sheets,

long Range );

Синтаксис COM:

HRESULT AddSheets( BSTR FileName,

VARIANT Sheets,

ksSheetsRangeEnum Range,

BOOL * Result );

Входные параметры:

| FileName | \- имя файла, из которого надо добавить листы, |
| --- | --- |
| Sheets | \- массив VT_ARRAY | VT_DISPATCH листов документа, |
| Range | \- тип диапазона страниц из перечисления [ksSheetsRangeEnum](kssheetsrangeenum.md). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет добавить в задание на печать листы указанного документа.

2\. Если вместо имени файла передается пустая строка, то добавляются листы активного документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |