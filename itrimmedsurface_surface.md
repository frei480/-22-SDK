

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс ITrimmedSurface ](itrimmedsurface.md) > [ITrimmedSurface - свойства ](itrimmedsurface_props.md) Surface - Усекаемая поверхность | Scroll [ [ [ ](bc3308967.md "К следующему разделу")](itrimmedsurface_props.md "На уровень выше")](itrimmedsurface_sense.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itrimmedsurface.md)

Тип данных: VARIANT

Синтаксис Automation:

| Surface = Object.Surface | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Surface = Surface | Установить свойство ([* ](1.md)) |
| Surface = Object.GetSurface() | Получить свойство ([**](2.md)) |
| Object.SetSurface( Surface ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Surface( &Surface ) | Получить свойство |
| --- | --- |
| Object.put_Surface( Surface ) | Установить свойство |
  
Свойство позволяет устанавливать и получать усекаемую поверхность. В качестве усекаемой поверхности может использоваться связная совокупность граней одного тела или одной поверхности. Если грань одна, используется тип VARIANT-а VT_DISPATCH, если несколько - тип VARIANT-а VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |