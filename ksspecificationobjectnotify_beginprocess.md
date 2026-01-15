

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksSpecificationObjectNotify ](ksspecificationobjectnotify.md) > [ksSpecificationObjectNotify - события ](ksspecificationobjectnotify_events.md) BeginProcess - Начало редактирования\создания объекта | Scroll [ [ [ ](ksspecificationobjectnotify_cellbeginedit.md "К следующему разделу")](ksspecificationobjectnotify_events.md "На уровень выше")](ksspecificationobjectnotify_begingeomchange.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecificationobjectnotify.md)

Синтаксис Automation:

BOOL BeginProcess( long pType, ISpecificationObject * obj );

Входные параметры:

| obj | \- указатель на интерфейс [ISpecificationObject](ispecificationobject.md) редактируемого объекта спецификации, |
| --- | --- |
| pType | \- тип объекта из перечисления [ksSpecificationObjectTypeEnum](ksspecificationobjecttypeenum.md)( SPC_BASE_OBJECT, SPC_COMMENT ). |
  
Возвращаемое значение:

| TRUE | \- редактировать\создать объект, |
| --- | --- |
| FALSE | \- запрещает редактирование\создание объекта объекта. |
  
Примечание:

Индекс события задан в перечислении событий для объектов спецификации [ksSpcObjectNotifyEnum](ksspcobjectnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |