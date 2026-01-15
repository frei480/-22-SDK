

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - свойства ](ispline3d_props.md) SplineOrder - Порядок сплайна | Scroll [ [ [ ](ispline3d_splinetransitiontype.md "К следующему разделу")](ispline3d_props.md "На уровень выше")](ispline3d_splineonpoles.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Тип данных: long

Значения свойства:

| TRUE | \- сплайн по полюсам, |
| --- | --- |
| FALSE | \- сплайн по точкам. |
  
Синтаксис Automation:

| SplineOrder = iObject.SplineOrder; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SplineOrder = SplineOrder; | Установить свойство ([* ](1.md)) |
| SplineOrder = iObject.GetSplineOrder(); | Получить свойство ([**](2.md)) |
| iObject.SetSplineOrder(SplineOrder); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SplineOrder (&SplineOrder) | Получить свойство |
| --- | --- |
| iObject->put_SplineOrder (SplineOrder) | Установить свойство |
  
Примечание.

Свойство позволяет получить/установить порядок сплайна. Значение порядка кривой должно принадлежать диапазону 3 ... 10.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |