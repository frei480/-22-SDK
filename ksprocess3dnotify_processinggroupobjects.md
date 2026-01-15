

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksProcess3DNotify\IProcess3DNotify ](ksprocess3dnotify.md) > [ksProcess3DNotify - методы ](ksprocess3dnotify_methods.md) ProcessingGroupObjects - Обработать объекты, пришедшие из рамки | Scroll [ [ [ ](ksprocess3dnotify_events.md "К следующему разделу")](ksprocess3dnotify_methods.md "На уровень выше")](ksprocess3dnotify_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess3dnotify.md)

Синтаксис Automation:

BOOL ProcessingGroupObjects( VARIANT Objects, long selectionType );

Синтаксис COM:

HRESULT ProcessingGroupObjects( VARIANT Objects, long selectionType, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Выходные параметры:

| Objects | \- массив объектов, |
| --- | --- |
| selectionType | \- тип выделения. |
  
Примечание

Если процесс должен поддерживать групповое селектирование рамкой, требуется установить свойство [IProcess3D::SelectionBandMode](iprocess3d_selectionbandmode.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |