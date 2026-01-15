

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob_PrinterSettings ](iprintjob_printersettings.md) > [IPrintJob_PrinterSettings - методы ](iprintjob_printersettings_methods.md) InitPrinterSettings - Установить настройки принтера | Scroll [ [ [ ](iprintjob_printersettings_loadprinterconfig.md "К следующему разделу")](iprintjob_printersettings_methods.md "На уровень выше")](iprintjob_printersettings_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob_printersettings.md)

Синтаксис Automation:

BOOL InitPrinterSettings( BSTR DeviceName,

BOOL IsPortraitPage,

long PaperSize,

long PaperLength,

long PaperWidth,

long PaperSource );

Синтаксис COM:

HRESULT InitPrinterSettings( BSTR DeviceName,

BOOL IsPortraitPage,

long PaperSize,

long PaperLength,

long PaperWidth,

long PaperSource,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| DeviceName | \- имя принтера, |
| --- | --- |
| IsPortraitPage | \- ориентация бумаги, |
| PaperSize | \- размер бумаги, |
| PaperLength | \- длина бумаги, |
| PaperWidth | \- ширина бумаги, |
| PaperSource | \- источник бумаги. |
  
Метод позволяет настроить параметры принтера или плоттера, на котором будут печататься документы.

Примечание:

Размер бумаги можно задать двумя способами:

1\. Константой, переданной параметром PaperSize. В этом случае параметры PaperLength и PaperWidth должны равняться -1.

2\. Задать произвольный размер с помощью параметров PaperLength и PaperWidth. В этом случае параметр PaperSize должен быть равен 0.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |