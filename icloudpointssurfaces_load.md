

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс ICloudPointsSurfaces ](icloudpointssurfaces.md) > [ICloudPointsSurfaces - методы ](icloudpointssurfaces_methods.md) Load - Прочитать точки поверхности из файла | Scroll [ [ [ ](iconicsurfaces.md "К следующему разделу")](icloudpointssurfaces_methods.md "На уровень выше")](icloudpointssurfaces_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icloudpointssurfaces.md)

Синтаксис Automation:

LPDISPATCH Load( BSTR FileName );

Синтаксис COM:

HRESULT Load( BSTR FileName, ICloudPointsSurface ** Result );

Возвращаемое значение:

Указатель на интерфейс поверхности по облаку точек [ICloudPointsSurface](icloudpointssurface.md)

Входные параметры:

FileName - имя файла

Метод позволяет создать поверхность по координатам точек, загруженным из файла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |