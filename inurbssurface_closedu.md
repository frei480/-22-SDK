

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс INurbsSurface ](inurbssurface.md) > [INurbsSurface - свойства ](inurbssurface_props.md) ClosedU - Признак замкнутости поверхности по U | Scroll [ [ [ ](inurbssurface_closedv.md "К следующему разделу")](inurbssurface_props.md "На уровень выше")](inurbssurface_boundarycount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbssurface.md)

Тип данных: BOOL

Синтаксис Automation:

| ClosedU = Object.ClosedU | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ClosedU = ClosedU | Установить свойство ([* ](1.md)) |
| ClosedU = Object.GetClosedU() | Получить свойство ([**](2.md)) |
| Object.SetClosedU( ClosedU ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ClosedU( &ClosedU ) | Получить свойство |
| --- | --- |
| Object.put_ClosedU( ClosedU ) | Установить свойство |
  
Примечание:

Свойство позволяет получить признак замкнутости поверхности по U.

Свойство позволяет также преобразовать представление поверхности из замкнутого по U представления в разомкнутое по U и наоборот, из разомкнутого представления в замкнутое. См также [INurbsSurface::ClosedV](inurbssurface_closedv.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |