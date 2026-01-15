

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) Грань (Интерфейсы ksFaceDefinition, IFaceDefinition) | Scroll [ [ [ ](ksfacedefinition_props.md "К следующему разделу")](int_additional.md "На уровень выше")](ksfacecollection_refresh.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс свойств грани.

| ksFaceDefinition | \- интерфейс Automation |
| --- | --- |
| IFaceDefinition | \- интерфейс COM |
  
Описание:

Грань - это объект топологии. Содержит информацию о геометрии (поверхность), информацию о связях с другими гранями (массив циклов) и признакj относительной ориентации нормали. Этот признак имеет значение TRUE, если он совпадает с направлением нормали математической поверхности.

Примечание:

Данный интерфейс может быть получен следующими способами:

•от интерфейса коллекции свойств грани [ksFaceCollection](ksfacecollection.md), [IFaceCollection](ksfacecollection.md),

•от интерфейса свойств ребра [ksEdgeDefinition](ksedgedefinition.md), [IEdgeDefinition](ksedgedefinition.md).

•используя метод интерфейса элемента модели [ksEntity::GetDefinition](ksentity_getdefinition.md) или [IEntity::GetDefinition](ksentity_getdefinition.md).

Подразделы:

[IFaceDefinition - свойства ](ksfacedefinition_props.md)

[IFaceDefinition - методы ](ksfacedefinition_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |