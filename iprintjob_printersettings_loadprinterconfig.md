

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob_PrinterSettings ](iprintjob_printersettings.md) > [IPrintJob_PrinterSettings - методы ](iprintjob_printersettings_methods.md) LoadPrinterConfig - Загрузить конфигурацию принтера | Scroll [ [ [ ](iprintjob_printersettings_saveprinterconfig.md "К следующему разделу")](iprintjob_printersettings_methods.md "На уровень выше")](iprintjob_printersettings_initprintersettings.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob_printersettings.md)

Синтаксис Automation:

BOOL LoadPrinterConfig( BSTR FileName );

Синтаксис COM:

HRESULT LoadPrinterConfig( BSTR FileName, BOOL * Result );

Входные параметры:

| FileName | \- имя файла конфигурации. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Метод позволяет загрузить настройки печати из файла.

Примечание:

Если в качестве параметра передать пустую строку, то будет загружена конфигурация из настроек в зависимости от типа принтера

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |