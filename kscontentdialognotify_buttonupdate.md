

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksContentDialogNotify ](kscontentdialognotify.md) > [ksContentDialogNotify - методы ](kscontentdialognotify_methods.md) ButtonUpdate - Установка состояния кнопки панели | Scroll [ [ [ ](kscontentdialognotify_createcontentcallback.md "К следующему разделу")](kscontentdialognotify_methods.md "На уровень выше")](kscontentdialognotify_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscontentdialognotify.md)

Синтаксис Automation:

BOOL ButtonUpdate( long ButtonID, long * Check, BOOL * Enable );

Синтаксис COM:

HRESULT ButtonUpdate( long ButtonID, long * Check, BOOL * Enable, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| ButtonID | \- идентификатор команды панели диалога, |
| --- | --- |
| Check | \- состояние кнопки (Нажата\Отжата), |
| Enable | \- доступность команды. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |