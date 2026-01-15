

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) Ребро (Интерфейсы ksEdgeDefinition, IEdgeDefinition) | Scroll [ [ [ ](ksedgedefinition_propers.md "К следующему разделу")](int_additional.md "На уровень выше")](ksvertexdefinition_getpoint.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс свойств ребра.

| ksEdgeDefinition | \- интерфейс Automation |
| --- | --- |
| IEdgeDefinition | \- интерфейс COM |
  
Описание:

Ребро содержит информацию о математической кривой в трехмерном пространстве, о вершинах и о присоединенных гранях. Ориентация ребра относительно грани является положительной, если грань расположена слева от него или отрицательной, если справа.

Примечание:

Данный интерфейс можно получить, используя следующие методы:

•метод интерфейса элемента модели [ksEntity::GetDefinition](ksentity_getdefinition.md) или [IEntity::GetDefinition](ksentity_getdefinition.md)

•методы интерфейса [ksEdgeCollection](ksedgecollection.md) или [IEdgeCollection](ksedgecollection.md).

Подразделы:

[IEdgeDefinition - свойства ](ksedgedefinition_propers.md)

[IEdgeDefinition - методы ](ksedgedefinition_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |