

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IRotateds ](irotateds.md) > [IRotateds - методы ](irotateds_methods.md) Add - Создает новую операцию вращения и добавляет ее в коллекцию | Scroll [ [ [ ](iscalings3d.md "К следующему разделу")](irotateds_methods.md "На уровень выше")](irotateds_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](irotateds.md)

Синтаксис Automation:

LPDISPATCH Add( ksObj3dTypeEnum RotatedType );

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum RotatedType, IRotated ** Result );

Возвращаемое значение:

Указатель на интерфейс операции вращения IRotatedIRotated.htm.

Входные параметры:

RotatedType - тип операции

Примечание:

Для создания операций вращения и вырезания вращением надо получать коллекцию у контейнера трехмерных объектов с помощью свойства [IModelContainer::Rotateds](imodelcontainer_rotateds.md), для создания поверхности вращения - у контейнера поверхностей с помощью свойства [ISurfaceContainer::RotatedSurfaces](isurfacecontainer_rotatedsurfaces.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |