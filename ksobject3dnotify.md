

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) Интерфейс событий документа-модели ksObject3DNotify/IObject3DNotify | Scroll [ [ [ ](ksobject3dnotify_events.md "К следующему разделу")](eventscommon.md "На уровень выше")](ksdocument3dnotify_isnotifyprocess.md "К предыдущему разделу") |
| --- | --- |
  
| ksObject3DNotify | \- интерфейс Automation |
| --- | --- |
| IObject3DNotify | \- интерфейс COM |
  
Позволяют контролировать редактирование объектов документа-модели.

В Automation источник событий для подписки [Object3DNotify](object3dnotify.md) можно получить при помощи метода [ksPart::GetObject3DNotify](object3dnotify.md).

В СOM контейнером для подписки является указатель на компонент - IPart.

Дополнительный параметр при подписке задает объекты, для которых предназначен данный интерфейс событий. Таким параметром является либо [тип объекта](obj3dtype.md) (o3d_unknown...o3d_sketch, o3d_axis2Planes...o3d_thread, o3d_part, o3d_feature), либо указатель на объект.

•Если задан тип объекта, события генерируются для всех объектов этого типа.

•Если задан указатель на объект, события генерируются только для этого объекта.

•Если задан тип объектов o3d_unknown, события генерируются для всех объектов.

В процессе обработки события можно получить информацию о редактировании объекта при помощи интерфейса [IObject3DNotifyResult](ksobject3dnotifyresult.md) для COM или [ksObject3DNotifyResult](ksobject3dnotifyresult.md) для Automation.

В Automation получить интерфейс результата можно при помощи метода [ksPart::GetObject3DNotifyResult](kspart_getobject3dnotifyresult.md).

В COM получить интерфейс результата можно при помощи экспортной функции [IPart::GetObject3DNotifyResult](kspart_getobject3dnotifyresult.md).

Подразделы:

[ksObject3DNotify - события ](ksobject3dnotify_events.md)

[IObject3DNotify - методы ](ksobject3dnotify_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |