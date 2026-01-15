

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurface ](imeshpointssurface.md) > [IMeshPointsSurface - свойства ](imeshpointssurface_props.md) PointType - Тип параметров построения точки поверхности | Scroll [ [ [ ](bc2291576.md "К следующему разделу")](imeshpointssurface_props.md "На уровень выше")](imeshpointssurface_pointparameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imeshpointssurface.md)

Тип данных: из перечисления [ksPoint3DTypeEnum](kspoint3dtypeenum.md)

Синтаксис Automation:

| PointType = Object.PointType( UIndex, VIndex ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.PointType( UIndex, VIndex ) = PointType | Установить свойство ([* ](1.md)) |
| PointType = Object.GetPointType( UIndex, VIndex ) | Получить свойство ([**](2.md)) |
| Object.SetPointType( UIndex, VIndex, PointType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_PointType( UIndex, VIndex, &PointType ) | Получить свойство |
| --- | --- |
| Object.put_PointType( UIndex, VIndex, PointType ) | Установить свойство |
  
Входные параметры:

| long UIndex | \- индекс точки по U, |
| --- | --- |
| long VIndex | \- индекс точки по V. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |