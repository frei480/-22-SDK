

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify.md) > [ksKompasObjectNotify - события ](kskompasobjectnotify_events.md) ChangeActiveDocument - Переключение на другой активный документ | Scroll [ [ [ ](kskompasobjectnotify_createdocument.md "К следующему разделу")](kskompasobjectnotify_events.md "На уровень выше")](kskompasobjectnotify_beginrequestfiles.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL ChangeActiveDocument (LPDISPATCH pDoc, long docType);

Входные параметры:

| pDoc | \- указатель на интерфейс IDispatch открытого документа, |
| --- | --- |
| docType | [\- тип документа ](doctype.md)[DocType](doctype.md)[.](doctype.md) |
  
Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Синтаксис COM:

BOOL ChangeActiveDocument(long pDoc, int docType);

Входные параметры:

| pDoc | \- указатель на открытый документ, |
| --- | --- |
| docType | [\- тип документа ](doctype.md)[DocType](doctype.md)[.](doctype.md) |
  
Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Примечание:

1\. Источником события является интерфейс [KompasObject](kompasobject.md).

2\. Индекс события задан в [перечислении событий приложения...](kskompasobjectnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |