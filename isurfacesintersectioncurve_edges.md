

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISurfacesIntersectionCurve ](isurfacesintersectioncurve.md) > [ISurfacesIntersectionCurve - свойства ](isurfacesintersectioncurve_props.md) Edges - Количество массивов ребер в кривой пересечения поверхностей | Scroll [ [ [ ](isurfacesintersectioncurve_edgescheck.md "К следующему разделу")](isurfacesintersectioncurve_props.md "На уровень выше")](isurfacesintersectioncurve_edgesarrayscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isurfacesintersectioncurve.md)

Тип данных: VARIANT

Синтаксис Automation:

| Edges = Object.Edges( EdgesArrayIndex ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Edges = Object.GetEdges( EdgesArrayIndex ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Edges( EdgesArrayIndex, &Edges ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| EdgesArrayIndex | \- индекс массива ребер |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

В зависимости от количества ребер возвращается:

•нет ребер - VT_EMPTY (если указан неправильный индекс или ребра не созданы),

•одно ребро - VT_DISPATCH,

•более одного ребра - VT_ARRAY | VT_DISPATCH.

Индекс должен быть в диапазоне 0...[ISurfacesIntersectionCurve::EdgesArraysCount](isurfacesintersectioncurve_edgesarrayscount.md)-1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |