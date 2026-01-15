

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление библиотек типа Converter ](cr95008.md) > [Интерфейс IKompasConverter ](ikompasconverter.md) > [IKompasConverter - свойства ](ikompasconverter_props.md) GetFilter -Получить фильтр и номер команды по типу документа | Scroll [ [ [ ](ikompasconverter_convert.md "К следующему разделу")](ikompasconverter_props.md "На уровень выше")](ikompasconverter_converterparameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasconverter.md)

Синтаксис Automation:

BSTR * GetFilter ( long docType, BOOL saveAs, long * command );

Синтаксис COM:

HRESULT GetFilter ( [in] long docType,

[in] VARIANT_BOOL saveAs,

[out] long * command,

[out, retval] BSTR* Result );

Входные параметры:

| docType | при импорте в КОМПАС-документ - тип документа из перечисления [DocumentTypeEnum](documenttypeenum.md), при экспорте КОМПАС-документа - тип документа, в который производится экспорт; перечисление типов документов должно быть задано в конверторе. Например, для конвертора в DXF и DWG используются типы: #define FORMAT_DXF 1 // ID команды для работы с DXF #define FORMAT_DWG 2 // ID команды для работы с DWG |
| --- | --- |
| saveAs | \- TRUE - экспорт документа КОМПАС, \- FALSE - импорт в документ КОМПАС. |
  
Выходные параметры:

| command | \- номер команды. |
| --- | --- |
  
Возвращаемое значение:

| фильтр | \- строка с справочным значением (например, "КОМПАС-фрагменты (*.myfrw | *.myfrw | " ), которое используется в диалогах открытия и сохранения файлов. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |