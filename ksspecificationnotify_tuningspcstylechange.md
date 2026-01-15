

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий спецификации ksSpecificationNotify/ISpecificationNotify ](ksspecificationnotify.md) > [ISpecificationNotify - события ](ksspecificationnotify_events.md) TuningSpcStyleChange - Настройки спецификации изменились | Scroll [ [ [ ](ksspecificationnotify_methods.md "К следующему разделу")](ksspecificationnotify_events.md "На уровень выше")](ksspecificationnotify_tuningspcstylebeginchange.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecificationnotify.md)

Синтаксис Automation:

BOOL TuningSpcStyleChange (BSTR libName, long numb, BOOL isOk);

Синтаксис COM:

BOOL TuningSpcStyleChange (char * libName, long numb, BOOL isOk);

Входные параметры:

| libName | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации, |
| isOk | \- результат изменения настроек спецификации. |
  
Возвращаемое значение:

|  | \- не используется. |
| --- | --- |
  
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