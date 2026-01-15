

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurface ](imeshpointssurface.md) > [IMeshPointsSurface - свойства ](imeshpointssurface_props.md) PointParameters - Интерфейс параметров точки поверхности | Scroll [ [ [ ](imeshpointssurface_pointtype.md "К следующему разделу")](imeshpointssurface_props.md "На уровень выше")](imeshpointssurface_columnscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imeshpointssurface.md)

Тип данных: указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| PointParameters = Object.PointParameters( UIndex, VIndex ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| PointParameters = Object.GetPointParameters( UIndex, VIndex ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_PointParameters( UIndex, VIndex, &PointParameters ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| long UIndex | \- индекс точки по U, |
| --- | --- |
| long VIndex | \- индекс точки по V. |
  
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