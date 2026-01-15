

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IEquidistantSurface ](iequidistantsurface.md) > [IEquidistantSurface - свойства ](iequidistantsurface_props.md) BaseSurface - Базовая поверхность для эквидистантной поверхности (грань или совокупность граней) | Scroll [ [ [ ](iequidistantsurface_direction.md "К следующему разделу")](iequidistantsurface_props.md "На уровень выше")](iequidistantsurface_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iequidistantsurface.md)

Тип данных: VARIANT

Синтаксис Automation:

| BaseSurface = Object.BaseSurface | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BaseSurface = BaseSurface | Установить свойство ([* ](1.md)) |
| BaseSurface = Object.GetBaseSurface() | Получить свойство ([**](2.md)) |
| Object.SetBaseSurface( BaseSurface ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseSurface( &BaseSurface ) | Получить свойство |
| --- | --- |
| Object.put_BaseSurface( BaseSurface ) | Установить свойство |
  
Примечание:

В качестве базовой поверхности могут использоваться следующие объекты:

•грань тела или поверхности;

•связная совокупность граней одного тела или поверхности.

Связная совокупность граней — множество граней, каждая из которых имеет общее ребро хотя бы еще с одной гранью этого множества, причем одно ребро одновременно принадлежит не более чем двум граням.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |