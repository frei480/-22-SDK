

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


| [API интерфейсов. Версия 7](applicate.md) > [Текстовый документ ](bd1748865.md) > [Интерфейс ITextDocumentSectionsManager ](itextdocumentsectionsmanager.md) > [ITextDocumentSectionsManager - методы ](itextdocumentsectionsmanager_methods.md) MoveSection - Переместить раздел | Scroll [ [ [ ](itextdocumentsection.md "К следующему разделу")](itextdocumentsectionsmanager_methods.md "На уровень выше")](itextdocumentsectionsmanager_movelinestosection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextdocumentsectionsmanager.md)

Синтаксис Automation:

BOOL MoveSection( long SectionIndex, long NewSectionIndex );

Синтаксис COM:

HRESULT MoveSection( long SectionIndex, long NewSectionIndex, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
  
Входные параметры:

| SectionIndex | \- индекс перемещаемого раздела, |
| --- | --- |
| NewSectionIndex | \- индекс раздела, перед которым будет размещаться перемещаемый раздел. |
  
Примечания:

Метод перемещает выбранный раздел в определенное место текстового документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |