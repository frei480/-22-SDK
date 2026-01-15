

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IImportedSurfaces ](iimportedsurfaces.md) > [IImportedSurfaces - методы ](iimportedsurfaces_methods.md) Load - Прочитать поверхность из файла | Scroll [ [ [ ](imeshpointssurfaces.md "К следующему разделу")](iimportedsurfaces_methods.md "На уровень выше")](iimportedsurfaces_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iimportedsurfaces.md)

Синтаксис Automation:

VARIANT Load( BSTR FileName,

BOOL SewSurfaces );

Синтаксис COM:

HRESULT Load( BSTR FileName,

BOOL SewSurfaces,

VARIANT * Result );

Возвращаемое значение:

Массив VT_ARRAY | VT_DISPATCH поверхностей;

Входные параметры:

| FileName | \- имя файла, |
| --- | --- |
| SewSurfaces | \- сшивать поверхности. |
  
Метод позволяет загрузить поверхности из файла .igs или .sat.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |