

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс ICloudPointsSurface ](icloudpointssurface.md) > [ICloudPointsSurface - свойства ](icloudpointssurface_props.md) AssociationObject - Установить опорный объект для вершины | Scroll [ [ [ ](icloudpointssurface_buildingtype.md "К следующему разделу")](icloudpointssurface_props.md "На уровень выше")](icloudpointssurface_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icloudpointssurface.md)

Тип данных: указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| AssociationObject = Object.AssociationObject( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.AssociationObject( Index ) = AssociationObject | Установить свойство ([* ](1.md)) |
| AssociationObject = Object.GetAssociationObject( Index ) | Получить свойство ([**](2.md)) |
| Object.SetAssociationObject( Index, AssociationObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AssociationObject( Index, &AssociationObject ) | Получить свойство |
| --- | --- |
| Object.put_AssociationObject( Index, AssociationObject ) | Установить свойство |
  
Входные параметры:

long Index - индекс точки, для которой нужно установить опорный объект

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |