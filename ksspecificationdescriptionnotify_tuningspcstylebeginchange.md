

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksSpecificationDescriptionNotify ](ksspecificationdescriptionnotify.md) > [ksSpecificationDescriptionNotify - события ](ksspecificationdescriptionnotify_events.md) TuningSpcStyleBeginChange - Начало изменения настроек спецификации | Scroll [ [ [ ](ksspecificationdescriptionnotify_tuningspcstylechange.md "К следующему разделу")](ksspecificationdescriptionnotify_events.md "На уровень выше")](ksspecificationdescriptionnotify_synchronizationbegin.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecificationdescriptionnotify.md)

Синтаксис Automation:

BOOL TuningSpcStyleBeginChange( ISpecificationDescription * Descr );

Входные параметры:

| Descr | \- указатель на интерфейс [ISpecificationDescription](ispecificationdescription.md) редактируемого описания спецификации. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- изменить настройки спецификации, |
| --- | --- |
| FALSE | \- запрещает изменения настроек спецификации. |
  
Примечание:

Индекс события задан в перечислении событий для для Менеджера библиотек [ksSpecificationNotifyEnum](ksspecificationnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |