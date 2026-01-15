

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление библиотек типа Converter ](cr95008.md) > [Интерфейс IKompasConverter ](ikompasconverter.md) > [IKompasConverter - свойства ](ikompasconverter_props.md) CIonverterParameters - Получить параметры конвертора | Scroll [ [ [ ](ikompasconverter_getfilter.md "К следующему разделу")](ikompasconverter_props.md "На уровень выше")](ikompasconverter_canunloadlibrary.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasconverter.md)

Синтаксис Automation:

LPDISPATCH ConverterParameters( long command);

Синтаксис COM:

HRESULT ConverterParameters ( [in] long command, [out, retval] IUnknown** iParam );

Входные параметры:

| command | \- номер команды. |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс IUnknown | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Данный метод позволяет получить интерфейс параметров конвертирования.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |