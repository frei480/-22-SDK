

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksDocumentFrameNotify/IDocumentFrameNotify ](ksdocumentframenotify.md) > [ksDocumentFrameNotify, IDocumentFrameNotify - события ](ksdocumentframenotify_events.md) BeginPaintGL - Начало создания листа в контексте OpenGL | Scroll [ [ [ ](ksdocumentframenotify_closeframe.md "К следующему разделу")](ksdocumentframenotify_events.md "На уровень выше")](ksdocumentframenotify_beginpaint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumentframenotify.md)

Синтаксис Automation:

BOOL BeginCreateGLList (ksGLObject* glObj, long drawMode);

Синтаксис COM:

BOOL BeginCreateGLList (long drawMode);

Входные параметры:

| glObj | \- указатель на интерфейс [ksGLObject](ksglobject.md) вспомогательных данных для создания листа в контексте OpenGL; используется при работе под управлением внешнего контроллера, |
| --- | --- |
| drawMode | \- режим отображения документа-модели [KDocument3DDrawMode.](kdocument3ddrawmode.md) |
  
Возвращаемое значение:

| TRUE | \- модель продолжает отрисовываться, |
| --- | --- |
| FALSE | \- запретить перерисовывать модель. |
  
Примечание:

Индекс события задан в перечислении событий окна документа [ksDocumentFrameNotifyEnum](ksdocumentframenotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |