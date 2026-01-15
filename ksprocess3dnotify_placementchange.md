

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksProcess3DNotify\IProcess3DNotify ](ksprocess3dnotify.md) > [ksProcess3DNotify - события ](ksprocess3dnotify_events.md) PlacementChange- Изменение положения | Scroll [ [ [ ](ksprocess3dnotify_run.md "К следующему разделу")](ksprocess3dnotify_events.md "На уровень выше")](ksprocess3dnotify_filterobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess3dnotify.md)

Синтаксис Automation:

BOOL PlacementChange( LPDISPATCH Object );

Синтаксис COM:

BOOL PlacementChange( LPUNKNOWN Object );

Возвращаемое значение:

| TRUE | \- если параметры процесса изменились. |
| --- | --- |
  
Входные параметры:

| Object | \- указатель на выбранный объект: при использовании автоматизации указатель IModelObject, IPart7, IBody7 в зависимости от типа выбранного объекта, при использовании COM указатель IEntity, IPart, IBody в зависимости от типа выбранного объекта. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |