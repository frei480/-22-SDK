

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksDocumentFrameNotify/IDocumentFrameNotify ](ksdocumentframenotify.md) > [ksDocumentFrameNotify, IDocumentFrameNotify - события ](ksdocumentframenotify_events.md) BeginPaint - Начало отрисовки документа | Scroll [ [ [ ](ksdocumentframenotify_beginpaintgl.md "К следующему разделу")](ksdocumentframenotify_events.md "На уровень выше")](ksdocumentframenotify_beginpainttmpobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumentframenotify.md)

Синтаксис Automation:

BOOL BeginPaint (IPaintObject* paintObj);

Синтаксис COM:

BOOL BeginPaint (IUnknown* paintObj);

Входные параметры:

| paintObj | \- указатель на интерфейс [IPaintObject](ipaintobject.md) вспомогательных данных для отрисовки документа. |
| --- | --- |
  
Возвращаемое значение:

| FALSE | \- запретить отрисовку документа. |
| --- | --- |
  
Примечание:

1\. Индекс события задан в перечислении событий окна документа [ksDocumentFrameNotifyEnum](ksdocumentframenotifyenum.md).

2\. Если событие вернет значение FALSE, то КОМПАС-3D не будет отрисовывать документ; библиотека в этом случае должна сама выполнить всю отрисовку, событие ClosePaint посылаться не будет.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |