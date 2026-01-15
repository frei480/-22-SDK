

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksLibraryManagerNotify ](kslibrarymanagernotify.md) > [ksLibraryManagerNotify - события ](kslibrarymanagernotify_events.md) EditInsert - Редактирование документа из библиотеки документов | Scroll [ [ [ ](kslibrarymanagernotify_endexecute.md "К следующему разделу")](kslibrarymanagernotify_events.md "На уровень выше")](kslibrarymanagernotify_detach.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](kslibrarymanagernotify.md)

Синтаксис Automation:

BOOL EditInsert (ILibrary * PLibrary, IKompasDocument * pDoc, BOOL newFrw);

Синтаксис COM:

BOOL DeleteInsert (IUnknown * PInsert);

Входные параметры:

| PLibrary | \- интерфейс библиотеки, |
| --- | --- |
| pDoc | \- интерфейс редактируемого документа, |
| newFrw | \- TRUE - редактирование нового документа, \- FALSE - редактирование существующего документа. |
  
Возвращаемое значение:

|  | \- не используется. |
| --- | --- |
  
Примечание:

Индекс события задан в перечислении событий для для Менеджера библиотек [ksLibraryManagerNotifyEnum](kslibrarymanagernotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |