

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) Интерфейс IOleDrawingObject | Scroll [ [ [ ](ioledrawingobject_props.md "К следующему разделу")](bb2331024.md "На уровень выше")](iinsertionview_viewnumber.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс OLE-объекта.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IOleDrawingObject](ioledrawingobject.md)

Описание:

Интерфейс позволяет задавать параметры OLE-объекта.

Примечание:

1\. Интерфейс можно получить у коллекции OLE-объектов, используя свойство [IOleDrawingObjects::OleDrawingObject](ioledrawingobjects_oledrawingobject.md) или метод [IOleDrawingObjects::Add](ioledrawingobjects_add.md).

2\. После задания параметров OLE-объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. OLE-объект можно создать двумя способами:

•внедрить телом в документ (для этого требуется задать свойство [IOleDrawingObject::ClassId](ioledrawingobject_classid.md)),

•вставить по ссылке из файла (для этого требуется задать свойство [IOleDrawingObject::FileName](ioledrawingobject_filename.md)).

Подразделы:

[IOleDrawingObject - свойства ](ioledrawingobject_props.md)

[IOleDrawingObject - методы ](ioledrawingobject_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |