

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [Интерфейс IPrintJob_Sheet ](iprintjob_sheet_.md) > [IPrintJob_Sheet - методы ](iprintjob_sheet_methods.md) SetClipFrameGabarites - Установить выводимые на печать габариты листа | Scroll [ [ [ ](iprintjob_outputparameters.md "К следующему разделу")](iprintjob_sheet_methods.md "На уровень выше")](iprintjob_sheet_getclipframegabarites.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob_sheet_.md)

Синтаксис Automation:

BOOL SetClipFrameGabarites( double Left,

double Bottom,

double Right,

double Top );

Синтаксис COM:

HRESULT SetClipFrameGabarites( double Left,

double Bottom,

double Right,

double Top,

BOOL * Result );

Входные параметры:

| Left, Bottom, Right, Top | \- габариты рамки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет установить выводимые на печать габариты листа.

2\. Никакой из габаритов рамки не может быть больше соответствующего ему габарита листа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |