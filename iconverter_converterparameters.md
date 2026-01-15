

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


| [API интерфейсов. Версия 7](applicate.md) > [Конвертер файлов КОМПАС ](conv.md) > [Интерфейс IСonverter ](iconverter.md) > [IConverter - методы ](iconverter_methods.md) ConverterParameters - Получить интерфейс параметров конвертирования | Scroll [ [ [ ](iconverter_getfilter.md "К следующему разделу")](iconverter_methods.md "На уровень выше")](iconverter_convert.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconverter.md)

Синтаксис Automation:

LPDISPATCH ConverterParameters (long command);

Синтаксис COM:

HRESULT ConverterParameters ([in] long command, [out, retval] IUnknown ** PVal);

Входные параметры:

| command | \- номер команды, для которой необходимо получить интерфейс параметров. |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс IUnknown | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Данный метод позволяет получить интерфейс параметров конвертирования, который объявлен, реализован и поддерживается в самом конвертере.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |