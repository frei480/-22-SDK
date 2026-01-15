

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurfaces ](imeshpointssurfaces.md) > [IMeshPointsSurfaces - методы ](imeshpointssurfaces_methods.md) Load - Прочитать поверхность из файла | Scroll [ [ [ ](inurbssurfaces.md "К следующему разделу")](imeshpointssurfaces_methods.md "На уровень выше")](imeshpointssurfaces_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imeshpointssurfaces.md)

Синтаксис Automation:

LPDISPATCH Load( BSTR FileName );

Синтаксис COM:

HRESULT Load( BSTR FileName, IMeshPointsSurface ** Result );

Возвращаемое значение:

Указатель на интерфейс поверхности по сети точек [IMeshPointsSurface](imeshpointssurface.md).

Входные параметры:

FileName - имя файла.

Метод позволяет создать поверхность по координатам точек, загруженным из файла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |