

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IConicSurface](iconicsurface.md) > [IConicSurface - свойства](iconicsurface_propers.md) SideAngle - Значение угла для построения угла треугольника | Scroll [ [ [ ](iconicsurface_sideanglebuildingtype.md "К следующему разделу")](iconicsurface_propers.md "На уровень выше")](iconicsurface_sectioncurvetangentsurface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconicsurface.md)

Тип данных: double

Синтаксис Automation:

| SideAngle = Object.SideAngle( FirstSide, ValueType ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.SideAngle( FirstSide, ValueType ) = SideAngle | Установить свойство ([* ](1.md)) |
| SideAngle = Object.GetSideAngle( FirstSide, ValueType ) | Получить свойство ([**](2.md)) |
| Object.SetSideAngle( FirstSide, ValueType, SideAngle ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SideAngle( FirstSide, ValueType, &SideAngle ) | Получить свойство |
| --- | --- |
| Object.put_SideAngle( FirstSide, ValueType, SideAngle ) | Установить свойство |
  
Входные параметры:

| BOOL FirstSide | \- TRUE - первая сторона, FALSE - вторая сторона, |
| --- | --- |
| ValueType | \- тип движения сечения из перечисления [ksSideAngleTypeEnum](kssideangletypeenum.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |