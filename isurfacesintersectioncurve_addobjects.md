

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISurfacesIntersectionCurve ](isurfacesintersectioncurve.md) > [ISurfacesIntersectionCurve - методы ](isurfacesintersectioncurve_methods.md) AddObjects - Добавить элемент(ы) в указанный набор | Scroll [ [ [ ](isurfacesintersectioncurve_clear.md "К следующему разделу")](isurfacesintersectioncurve_methods.md "На уровень выше")](isurfacesintersectioncurve_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isurfacesintersectioncurve.md)

Синтаксис Automation:

BOOL AddObjects( BOOL ForArray1, VARIANT * Objects );

Синтаксис COM:

HRESULT AddObjects( BOOL ForArray1, VARIANT * Objects, BOOL * Res );

Выходные параметры:

| ForArray1 | \- TRUE - первый набор, \- FALSE - второй набор, |
| --- | --- |
| Objects | \- набор граней. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Примечание:

Если в набор добавляется одна грань, то ее можно передать как VT_DISPATCH.

Если в набор добавляется несколько граней, то нужно передать массив VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |