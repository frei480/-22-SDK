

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) OpenStampEx - Открыть составной объект "штамп" по номеру листа | Scroll [ [ [ ](setstampcolumntext.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](openstamp.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int OpenStampEx (int sheetNumb);

Входные параметры:

| sheetNumb | \- номер листа, начиная с 1. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Операторы [ColumnNumber](columnnumber.md) и [TextLine](textline.md), вводимые между операторами [OpenStampEx](openstampex.md) и [CloseStamp](closestamp.md), принадлежат штампу листа с номером sheetNumb.

2\. [ColumnNumber](columnnumber.md) определяет номер ячейки, куда помещать текcт.

3\. Номера определены в соответствии с ГОСТ на данный штамп.

4\. [CloseStamp](closestamp.md) возвращает указатель на штамп.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |