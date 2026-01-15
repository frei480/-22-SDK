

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksLibraryManagerNotify ](kslibrarymanagernotify.md) > [ksLibraryManagerNotify - события ](kslibrarymanagernotify_events.md) BeginInsertDocument - Запуск вставки документа из библиотеки | Scroll [ [ [ ](kslibrarymanagernotify_deleteinsert.md "К следующему разделу")](kslibrarymanagernotify_events.md "На уровень выше")](kslibrarymanagernotify_beginexecute.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kslibrarymanagernotify.md)

Синтаксис Automation:

BOOL BeginInsertDocument( LPDISPATCH PLibrary, long InsertionType, BSTR Insertion );

Синтаксис COM:

BOOL BeginInsertDocument( LPUNKNOWN PLibrary, long InsertionType, BSTR Insertion );

Возвращаемое значение:

| TRUE | \- запретить запуск стандартного процесса вставки, |
| --- | --- |
| FALSE | \- разрешить запуск стандартного процесса вставки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |