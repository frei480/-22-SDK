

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы пространственных кривых ](int_pr_curve.md) > [Сплайн (Интерфейсы ksSplineDefinition и ISplineDefinition) ](kssplinedefinition.md) > [ISplineDefinition - методы ](kssplinedefinition_methods.md) AddVertexAndAssociation - Добавить вершину по опорному объекту | Scroll [ [ [ ](kssplinedefinition_attachassociation.md "К следующему разделу")](kssplinedefinition_methods.md "На уровень выше")](kssplinedefinition_addvertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssplinedefinition.md)

Синтаксис Automation:

BOOL AddVertexAndAssociation (long index, LPDISPATCH obj, double weight);

Синтаксис COM:

BOOL AddVertexAndAssociation (long index, LPENTITY obj, double weight);

Входные параметры:

| index | \- индекс, с которым добавляется вершина, |
| --- | --- |
| obj | \- указатель на интерфейс точки [ksEntity](ksentity.md) или [IEntity](ksentity.md), |
| weight | \- вес вершины. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет добавить в пространственную кривую новую вершину. Координаты новой вершины будут равны координатам опорного объекта obj. Вес вершины равен weight.

2\. Объект (точка) obj становится опорным.

3\. Если index = -1 или значение index превышает количество вершин, то новая вершина добавляется после последней.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |