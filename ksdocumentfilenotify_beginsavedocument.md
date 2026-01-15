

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа; работа с файлом ksDocumentFileNotify/IDocumentFileNotify ](ksdocumentfilenotify.md) > [ksDocumentFileNotify/IDocumentFileNotify - события ](ksdocumentfilenotify_events.md) BeginSaveDocument - Начало сохранения документа | Scroll [ [ [ ](ksdocumentfilenotify_closedocument.md "К следующему разделу")](ksdocumentfilenotify_events.md "На уровень выше")](ksdocumentfilenotify_beginsaveasdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumentfilenotify.md)

Синтаксис Automation:

BOOL BeginSaveDocument (BSTR docName);

Синтаксис COM:

BOOL BeginSaveDocument (char * docName);

Входные параметры:

| docName | \- имя файла документа, с которым он будет сохранен. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- сохранить документ, |
| --- | --- |
| FALSE | \- не сохранять документ. |
  
Примечание:

1\. Индекс события задан в [перечислении событий документа...](ksdocumentfilenotifyenum.md).

2\. В Automation источником событий для подписки на данный интерфейс являются объекты:

•[ksDoсument2D](ksdocument2d.md)[ (чертеж, фрагмент),](ksdocument2d.md)

•[ksSpcDocument](ksspcdocument.md) (спецификация),

•[ksDocumentTxt](ksdocumenttxt.md) (текстовый документ),

•[ksDocument3D](ksdocument3d.md) (документ-модель).

3\. В СOM источником для подписки на данный интерфейс является указатель на документ.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |