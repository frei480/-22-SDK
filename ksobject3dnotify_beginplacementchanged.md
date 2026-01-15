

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа-модели ksObject3DNotify/IObject3DNotify ](ksobject3dnotify.md) > [ksObject3DNotify - события ](ksobject3dnotify_events.md) BeginPlacementChanged - Начало изменения положения объекта | Scroll [ [ [ ](ksobject3dnotify_beginprocess.md "К следующему разделу")](ksobject3dnotify_events.md "На уровень выше")](ksobject3dnotify_beginloadstatechange.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject3dnotify.md)

Синтаксис Automation:

BOOL BeginPlacementChanged (LPDISPATCH obj);

Синтаксис COM:

BOOL BeginPlacementChanged (LPUNKNOWN obj);

Входные параметры:

| Obj | \- указатель на интерфейс [ksFeature](ksfeature.md) ([IFeature](ksfeature.md)) либо [ksFeatureCollection](ksfeaturecollection.md) ([IFeatureCollection](ksfeaturecollection.md)). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- изменить положение объекта, |
| --- | --- |
| FALSE | \- изменение положения объекта запрещено. |
  
Примечание:

Индекс метода задан в [перечислении событий объектов документов-моделей...](ksobject3dnotifyenum.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |