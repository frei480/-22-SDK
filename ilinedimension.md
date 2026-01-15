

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) Интерфейс ILineDimension | Scroll [ [ [ ](ilinedimension_props.md "К следующему разделу")](bb2356896.md "На уровень выше")](iheightdimension_y2.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров линейного размера.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[ILineDimension](ilinedimension.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства линейного размера.

Интерфейс можно получить у коллекции линейных размеров, используя свойство [ILineDimensions::LineDimension](ilinedimensions_linedimension.md) или метод [ILineDimensions::Add](ilinedimensions_add.md).

После задания параметров размера требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает расстояние между точками (X1, Y1) и (X2, Y2).

Подразделы:

[ILineDimension - свойства ](ilinedimension_props.md)

[ILineDimension - методы](ilinedimension_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |