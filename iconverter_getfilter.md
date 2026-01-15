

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


| [API интерфейсов. Версия 7](applicate.md) > [Конвертер файлов КОМПАС ](conv.md) > [Интерфейс IСonverter ](iconverter.md) > [IConverter - методы ](iconverter_methods.md) GetFilter - Получить фильтр и номер команды по типу документа | Scroll [ [ [ ](iconverter_visualeditconvertparam.md "К следующему разделу")](iconverter_methods.md "На уровень выше")](iconverter_converterparameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconverter.md)

Синтаксис Automation:

BSTR * GetFilter (long docType, BOOL saveAs, long * command);

Синтаксис COM:

HRESULT GetFilter ([in] long docType,

[in] VARIANT_BOOL saveAs,

[out] long* command,

[out, retval] BSTR* Result);

Входные параметры:

| docType | \- при импорте в КОМПАС-документ - тип документа из перечисления [DocumentTypeEnum,](documenttypeenum.md) \- при экспорте КОМПАС-документа - тип документа, в который производится экспорт, перечисление типов документов, должно быть задано в конверторе. Например, для конвертора в DXF и DWG используются типы: #define FORMAT_DXF 1 // ID команды для работы с DXF #define FORMAT_DWG 2 // ID команды для работы с DWG |
| --- | --- |
| saveAs | \- TRUE - экспорт документа КОМПАС, \- FALSE - импорт в документ КОМПАС. |
  
Выходные параметры:

| command | \- номер команды. |
| --- | --- |
  
Возвращаемое значение:

| фильтр | \- строка со справочным значением (например 'КОМПАС-Фрагменты (*.myfrw) | *.myfrw | '), которое используется в диалогах Открыть файл и Сохранить файл. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |