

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISurfacesIntersectionCurve ](isurfacesintersectioncurve.md) > [ISurfacesIntersectionCurve - свойства ](isurfacesintersectioncurve_props.md) EdgesCheck - Признак выбора указанного по индексу массива ребер | Scroll [ [ [ ](isurfacesintersectioncurve_edgeschecks.md "К следующему разделу")](isurfacesintersectioncurve_props.md "На уровень выше")](isurfacesintersectioncurve_edges.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isurfacesintersectioncurve.md)

Тип данных: BOOL

Синтаксис Automation:

| EdgesCheck = Object.EdgesCheck( EdgesArrayIndex ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.EdgesCheck( EdgesArrayIndex ) = EdgesCheck | Установить свойство ([* ](1.md)) |
| EdgesCheck = Object.GetEdgesCheck( EdgesArrayIndex ) | Получить свойство ([**](2.md)) |
| Object.SetEdgesCheck( EdgesArrayIndex, EdgesCheck) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_EdgesCheck( EdgesArrayIndex, &EdgesCheck ) | Получить свойство |
| --- | --- |
| Object.put_EdgesCheck( EdgesArrayIndex, EdgesCheck ) | Установить свойство |
  
Входные параметры:

| EdgesArrayIndex | \- индекс массива ребер. |
| --- | --- |
  
Примечание:

Индекс должен быть в диапазоне 0...[ISurfacesIntersectionCurve::EdgesArraysCount](isurfacesintersectioncurve_edgesarrayscount.md)-1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |