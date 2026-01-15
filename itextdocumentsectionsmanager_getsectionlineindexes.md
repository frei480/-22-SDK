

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


| [API интерфейсов. Версия 7](applicate.md) > [Текстовый документ ](bd1748865.md) > [Интерфейс ITextDocumentSectionsManager ](itextdocumentsectionsmanager.md) > [ITextDocumentSectionsManager - методы ](itextdocumentsectionsmanager_methods.md) GetSectionLineIndexes - Получить индексы первой и последней строки раздела и число строк раздела | Scroll [ [ [ ](itextdocumentsectionsmanager_movelinestosection.md "К следующему разделу")](itextdocumentsectionsmanager_methods.md "На уровень выше")](itextdocumentsectionsmanager_addsectionat.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextdocumentsectionsmanager.md)

Синтаксис Automation:

long GetSectionLineIndexes( long SectionIndex, long * FirstLineIndex, long * LastLineIndex );

Синтаксис COM :

HRESULT GetSectionLineIndexes( long SectionIndex, long * FirstLineIndex, long * LastLineIndex, long * Result );

Возвращаемое значение:

|  | \- Число строк в разделе. |
| --- | --- |
  
Входные параметры:

| SectionIndex | \- Идентификатор раздела. |
| --- | --- |
  
Выходные параметры:

| FirstLineIndex | \- индекс строки, в которой начинается раздел, |
| --- | --- |
| LastLineIndex | \- индекс последней строки раздела. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |