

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Массив ориентированных ребер (Интерфейсы ksOrientedEdgeCollection, IOrientedEdgeCollection) ](ksorientededgecollection.md) > [Ориентированное ребро (Интерфейсы ksOrientedEdge, IOrientedEdge) ](ksorientededge.md) > [IOrientedEdge - методы ](ksorientededge_methods.md) GetAdjacentFace - Получить указатель на интерфейс грани, в цикл которой входит ребро | Scroll [ [ [ ](ksorientededge_getcurve3d.md "К следующему разделу")](ksorientededge_methods.md "На уровень выше")](ksorientededge_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksorientededge.md)

Синтаксис Automation:

LPDISPATCH GetAdjacentFace (BOOL facePlus);

Синтаксис COM:

LPFACEDEFINITION GetAdjacentFace (BOOL facePlus);

Входные параметры:

| facePlus | \- TRUE - ориентация грани относительно отрезка положительная, \- FALSE - ориентация грани относительно отрезка отрицательная. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksFaceDefinition](ksfacedefinition.md) или [IFaceDefinition](ksfacedefinition.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |