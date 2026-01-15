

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


| [API интерфейсов. Версия 7](applicate.md) > [Текстовый документ ](bd1748865.md) > [Интерфейс ITextDocumentSectionsManager ](itextdocumentsectionsmanager.md) > [ITextDocumentSectionsManager - методы ](itextdocumentsectionsmanager_methods.md) MoveLinesToSection - Перенести строки в другой раздел | Scroll [ [ [ ](itextdocumentsectionsmanager_movesection.md "К следующему разделу")](itextdocumentsectionsmanager_methods.md "На уровень выше")](itextdocumentsectionsmanager_getsectionlineindexes.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextdocumentsectionsmanager.md)

Синтаксис Automation:

BOOL MoveLinesToSection( ITextDocumentSection * Section, long FirstLineIndex, long LastLineIndex );

Синтаксис COM:

HRESULT MoveLinesToSection( ITextDocumentSection * Section, long FirstLineIndex, long LastLineIndex, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
  
Входные параметры:

| Section | \- индекс раздела, |
| --- | --- |
| FirstLineIndex | \- индекс строки, в которой начинается раздел, |
| LastLineIndex | \- индекс последней строки раздела. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |