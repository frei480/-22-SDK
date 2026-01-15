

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий спецификации ksSpecificationNotify/ISpecificationNotify ](ksspecificationnotify.md) > [ISpecificationNotify - события ](ksspecificationnotify_events.md) TuningSpcStyleBeginChange - Начало изменения настроек спецификации | Scroll [ [ [ ](ksspecificationnotify_tuningspcstylechange.md "К следующему разделу")](ksspecificationnotify_events.md "На уровень выше")](ksspecificationnotify_synchronizationbegin.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecificationnotify.md)

Синтаксис Automation:

BOOL TuningSpcStyleBeginChange (BSTR libName, long numb);

Синтаксис COM:

BOOL TuningSpcStyleBeginChange (char * libName, long numb);

Входные параметры:

| libName | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации. |
  
Возвращаемое значение:

| TRUE | \- изменить настройки спецификации, |
| --- | --- |
| FALSE | \- изменение настроек спецификации запрещено. |
  
Примечание:

Индекс метода установлен в [перечислении событий для спецификации...](ksspecificationnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |