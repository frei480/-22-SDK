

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IFormatLabelRules ](iformatlabelrules.md) > [IFormatLabelRules - методы ](iformatlabelrules_methods.md) AddPropertyFromLibrary - Добавить свойство из библиотеки в список правил | Scroll [ [ [ ](iformatlabelrules_clear.md "К следующему разделу")](iformatlabelrules_methods.md "На уровень выше")](iformatlabelrules_addpropertybyid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iformatlabelrules.md)

Синтаксис Automation:

BOOL AddPropertyFromLibrary( long IndexAt, BSTR FileName, double PropertyId, BOOL Use, BSTR Prefix );

Синтаксис COM:

HRESULT AddPropertyFromLibrary( long IndexAt, BSTR FileName, double PropertyId, BOOL Use, BSTR Prefix, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| IndexAt | \- индекс добавляемой настройки, |
| --- | --- |
| FileName | \- имя файла библиотеки, |
| PropertyId | \- указатель на интерфейс описания свойства [IProperty](iproperty.md), |
| Use | \- признак использования, |
| Prefix | \- префикс. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |