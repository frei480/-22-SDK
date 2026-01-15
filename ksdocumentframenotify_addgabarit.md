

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksDocumentFrameNotify/IDocumentFrameNotify ](ksdocumentframenotify.md) > [ksDocumentFrameNotify, IDocumentFrameNotify - события ](ksdocumentframenotify_events.md) AddGabarit - Рассчитывается общий габарит окна | Scroll [ [ [ ](ksdocumentframenotify_beginpainttmpobjects.md "К следующему разделу")](ksdocumentframenotify_events.md "На уровень выше")](ksdocumentframenotify_activate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumentframenotify.md)

Синтаксис Automation:

BOOL AddGabarit (IGabaritObject * gabObj);

Синтаксис COM:

BOOL AddGabarit (IUnknown* gabObj);

Входные параметры:

| gabObj | \- указатель на интерфейс [IGabaritObject](igabaritobject.md) вспомогательных данных для изменения габарита документа. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Примечание:

1\. Индекс события задан в перечислении событий окна документа [ksDocumentFrameNotifyEnum](ksdocumentframenotifyenum.md).

2\. Если на данное событие подписалось несколько библиотек, то заданные ими прямоугольники суммируются.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |