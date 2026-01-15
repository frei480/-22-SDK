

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Макрообъекты ](bb2346750.md) Интерфейс IMacroObject | Scroll [ [ [ ](imacroobject_props.md "К следующему разделу")](bb2346750.md "На уровень выше")](imacroobjects_add.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс нетипизированного макроэлемента.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IMacroObject](imacroobject.md)

[IAnnotativeContainer](iannotativecontainer.md)

[IDrawingContainer](idrawingcontainer.md)

[IBuildingContainer](ibuildingcontainer.md)

[ISymbols2DContainer](isymbols2dcontainer.md)

[IPropertyKeeper](ipropertykeeper.md)

Описание:

Интерфейс позволяет задавать параметры макроэлемента.

Примечание:

1\. Интерфейс можно получить, используя свойство коллекции макроэлементов [IMacroObjects::MacroObject](imacroobjects_macroobject.md) или метод [IMacroObjects::Add](imacroobjects_add.md).

2\. После задания параметров макроэлемента требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& IID, void** pif) ](recomendation.md)у данного интерфейса можно получить дополнительные интерфейсы:

•интерфейс контейнера аннотационных объектов [IAnnotativeContainer](iannotativecontainer.md),

•интерфейс контейнера объектов вида графического документа [IDrawingContainer](idrawingcontainer.md),

•интерфейс контейнера объектов СПДС [IBuildingContainer](ibuildingcontainer.md),

•интерфейс контейнера условных обозначений [ISymbols2DContainer](isymbols2dcontainer.md),

•интерфейс получения/редактирования значения свойств [IPropertyKeeper](ipropertykeeper.md).

Подразделы:

[IMacroObject - свойства ](imacroobject_props.md)

[IMacroObject - методы ](imacroobject_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |