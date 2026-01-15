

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа - модели ksDocument3DNotify/IDocument3DNotify ](ksdocument3dnotify.md) > [IDocument3DNotify - события ](ksdocument3dnotify_events.md) BeginChoiceMaterial - Начало выбора материала | Scroll [ [ [ ](ksdocument3dnotify_beginchoiceproperty.md "К следующему разделу")](ksdocument3dnotify_events.md "На уровень выше")](ksdocument3dnotify_loadcombinationchange.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3dnotify.md)

Синтаксис Automation:

BOOL BeginChoiceMaterial();

Синтаксис COM:

BOOL BeginChoiceMaterial();

Возвращаемое значение:

| TRUE | \- выбрать материал, |
| --- | --- |
| FALSE | \- выбор материала запрещен. |
  
Примечание:

1\. Индекс метода задан в [перечислении событий документа-модели...](ksdocument3dnotifyenum.md).

2\. Событие может приходить при редактировании параметров тела.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |