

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) > [Интерфейс IKompasDocument3D ](ikompasdocument3d.md) > [IKompasDocument3D - методы ](ikompasdocument3d_methods.md) CreateAttrEx - Создать атрибут по номеру типа атрибута из библиотеки libname | Scroll [ [ [ ](ikompasdocument3d_deletehistory.md "К следующему разделу")](ikompasdocument3d_methods.md "На уровень выше")](ikompasdocument3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d.md)

Синтаксис Automation:

LPDISPATCH CreateAttrEx( double AttrID, BSTR Libname, VARIANT Objects, IPart7 * SourcePart );

Синтаксис COM:

HRESULT CreateAttrEx( double AttrID, BSTR Libname, VARIANT Objects, IPart7 * SourcePart, IAttribute ** Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IAttribute](iattribute.md) |
| --- | --- |
  
Входные параметры:

| AttrID | \- уникальный номер типа атрибута, |
| --- | --- |
| Libname | \- имя библиотеки типов атрибутов, если libname = NULL, то тип атрибута берется из текущего документа, |
| Objects | \- массив VT_ARRAY | VT_DISPATCH объектов, для которых назначается атрибут, |
| SourcePart | \- указатель на интерфейс вставки детали [IPart](kspart.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |