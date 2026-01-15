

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksModelObjectNotify ](ksmodelobjectnotify.md) > [ksModelObjectNotify - события ](ksmodelobjectnotify_events.md) BeginProcess - Начало редактирования\создания объекта | Scroll [ [ [ ](ksmodelobjectnotify_beginpropertychanged.md "К следующему разделу")](ksmodelobjectnotify_events.md "На уровень выше")](ksmodelobjectnotify_beginplacementchanged.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmodelobjectnotify.md)

Синтаксис Automation:

BOOL BeginProcess (long pType, VARIANT Obj);

Входные параметры:

| iObj | \- VARIANT с типом VT_DISPATCH, если событие генерируется для одного объекта, \- массив SafeArray объектов, если событие генерируется для более чем одного объекта, |
| --- | --- |
| pType | -тип объекта из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
  
Возвращаемое значение:

| TRUE | \- редактировать\создать объект, |
| --- | --- |
| FALSE | \- запрещает редактирование\создание объекта объекта. |
  
Примечание:

1\. Индекс события задан в перечислении событий для объектов документов-моделей [KsObject3DNotifyEnum](ksobject3dnotifyenum.md).

2\. Контейнером событий ksModelObjectNotify может использоваться объект документа-модели [IModelObject](imodelobject.md) и коллекция объектов [IModelObjects](imodelobjects.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |