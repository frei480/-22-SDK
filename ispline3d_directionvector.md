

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - свойства ](ispline3d_props.md) DirectionVector - Направляющий вектор в точке сопряжения | Scroll [ [ [ ](ispline3d_knots.md "К следующему разделу")](ispline3d_props.md "На уровень выше")](ispline3d_curvatureradius.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Тип данных: Указатель на интерфейс [IVector3D](ivector3d.md).

Синтаксис Automation:

| DirectionVector = Object.DirectionVector( PointIndex, VectorIndex, PVal ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| DirectionVector = Object.GetDirectionVector( PointIndex, VectorIndex, PVal ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DirectionVector( PointIndex, VectorIndex, PVal, &DirectionVector ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| long PointIndex | \- индекс точки. |
| --- | --- |
| VectorIndex | \- cпособ создания сопряжения в заданной вершине сплайна из перечисления [ksTransitionVectorIndexEnum](kstransitionvectorindexenum.md). |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |