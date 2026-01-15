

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) RunTakeCreateObjectProc - Запустить подчиненный режим создания объектов | Scroll [ [ [ ](ksdocument3d_save.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_removemateconstraint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL RunTakeCreateObjectProc( long processType, LPDISPATCH takeObject, BOOL needCreateTakeObj, BOOL lostTakeObj )

Синтаксис COM:

BOOL RunTakeCreateObjectProc( long processType, LPUNKNOWN takeObject, BOOL needCreateTakeObj, BOOL lostTakeObj );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| ProcessType | \- тип подпроцесса, |
| --- | --- |
| TakeObject | \- указатель на интерфейс редактируемого в подпроцессе объекта. |
| NeedCreateTakeObj | \- необходимость создания объекта в подпроцессе, |
| LostTakeObj- | \- TRUE - фиксировать параметры создаваемого объекта. |
  
Функция позволяет запустить следующие подпроцессы

| prPoint3D | Точка 3D |
| --- | --- |
| prAxisByDirection | Ось через вершину по объекту |
| prCAxis2Points | Ось по двум точкам |
| prCAxis2Planes | Ось по двум плоскостям |
| prCAxisConeface | Ось конической грани |
| prCAxisEdge | Ось, проходящая через ребро |
| prContour3D | Контур 3D |
| prLocalCoordinateSystem | Локальная система координат |
| prIsoparamCurve | Изопараметрическая кривая |
| prEquidistant3D | Эквидистанта 3D |
| prCPlaneOffset | Смещённая плоскость |
| prCPlane3Points | Плоскость по 3-м точкам |
| prCPlaneAngle | Плоскость под углом |
| prCPlaneEdgePoint | Плоскость через ребро и вершину |
| prCPlaneParallel | Плоскость через вершину параллельно другой плоскости |
| prCPlanePerpendicular | Плоскость через вершину перпендикулярно ребру |
| prCPlaneNormalToSurface | Нормальная плоскость |
| prCPlaneTangentToSurface | Касательная плоскость |
| prCPlaneLineToEdge | Плоскость через ребро параллельно/перпендикулярно другому ребру |
| prCPlaneLineToFlat | Плоскость через ребро параллельно/перпендикулярно грани |
| prCPlaneMiddle | Средняя плоскость |
| prCPlaneTangentAtPoint | Плоскость, касательная к грани в точке |
| prCPlaneAtCurve | Плоскость через плоскую кривую |
| prMateParallel | Сопряжения компонентов - Параллельность |
| prMatePerpendicular | Сопряжения компонентов - Перпендикулярность |
| prMateOnDistance | Сопряжения компонентов - На расстоянии |
| prMateOnAngle | Сопряжения компонентов - Под углом |
| prMateTangent | Сопряжения компонентов - Касание |
| prMateConcentric | Сопряжения компонентов - Соосность |
| prMateCoincident | Сопряжения компонентов - Совпадение |
| prMateSymmetry | Сопряжения компонентов - Симметрия |
| prMateDependent | Сопряжения компонентов - Зависимое положение |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |