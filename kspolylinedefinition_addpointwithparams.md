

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы пространственных кривых ](int_pr_curve.md) > [Ломаная ( Интерфейсы ksPolyLineDefinition и IPolygonalLineDefinition) ](kspolylinedefinition.md) > [IPolygonalLineDefinition - методы ](kspolylinedefinition_methods.md) AddPointWithParams - Создать новую вершину | Scroll [ [ [ ](kspolylinedefinition_addvertex.md "К следующему разделу")](kspolylinedefinition_methods.md "На уровень выше")](kspolylinedefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspolylinedefinition.md)

Синтаксис Automation:

LPDISPATCH AddPointWithParams( int index );

Синтаксис COM:

LPPOLYGONALLINEVERTEXPARAM AddPointWithParams( int index );

Входные параметры:

| index | \- индекс новой вершины. |
| --- | --- |
  
Возвращаемое значение:

| \- указатель на интерфейс параметров вершины ломаной [IPolygonalLineVertexParam](kspolylinevertexparam.md) или [ksPolyLineVertexParam](kspolylinevertexparam.md), |  |
| --- | --- |
  
Примечание:

Если индекс равен-1, вершина добавляется в конец.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |