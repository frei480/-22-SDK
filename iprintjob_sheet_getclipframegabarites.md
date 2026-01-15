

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [Интерфейс IPrintJob_Sheet ](iprintjob_sheet_.md) > [IPrintJob_Sheet - методы ](iprintjob_sheet_methods.md) GetClipFrameGabarites - Получить выводимые на печать габариты листа | Scroll [ [ [ ](iprintjob_sheet_setclipframegabarites.md "К следующему разделу")](iprintjob_sheet_methods.md "На уровень выше")](iprintjob_sheet_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob_sheet_.md)

Синтаксис Automation:

BOOL GetClipFrameGabarites( double * Left,

double * Bottom,

double * Right,

double * Top );

Синтаксис COM:

HRESULT GetClipFrameGabarites( double * Left,

double * Bottom,

double * Right,

double * Top,

BOOL * Result );

Выходные параметры:

| Left, Bottom, Right, Top | \- габариты рамки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить выводимые на печать габариты листа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |