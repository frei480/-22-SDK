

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksLibraryManagerNotify ](kslibrarymanagernotify.md) > [ksLibraryManagerNotify - события ](kslibrarymanagernotify_events.md) TryExecute - Попытка выполнения команды библиотеки | Scroll [ [ [ ](ksmodelobjectnotify.md "К следующему разделу")](kslibrarymanagernotify_events.md "На уровень выше")](kslibrarymanagernotify_systemcontrolstop.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kslibrarymanagernotify.md)

Синтаксис Automation:

BOOL TryExecute( ILibrary * PLibrary, long CommandID );

Синтаксис COM

HRESULT TryExecute( ILibrary * PLibrary, long CommandID, BOOL * Result );

Возвращаемое значение:

| TRUE | \- если нужно разрешить запуск команды. |
| --- | --- |
  
Входные параметры:

| PLibrary | \- указатель на интерфейс библиотеки, |
| --- | --- |
| CommandID | \- номер команды. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |