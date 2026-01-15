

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


| [API интерфейсов. Версия 7](applicate.md) > [Текстовый документ ](bd1748865.md) > [Интерфейс ITextDocumentSectionsManager ](itextdocumentsectionsmanager.md) > [ITextDocumentSectionsManager - методы ](itextdocumentsectionsmanager_methods.md) AddSectionAt - Добавить раздел | Scroll [ [ [ ](itextdocumentsectionsmanager_getsectionlineindexes.md "К следующему разделу")](itextdocumentsectionsmanager_methods.md "На уровень выше")](itextdocumentsectionsmanager_addsection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextdocumentsectionsmanager.md)

Синтаксис Automation:

LPDISPATCH AddSectionAt( long Index );

Синтаксис COM :

HRESULT AddSectionAt( long Index, ITextDocumentSection * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ITextDocumentSection](itextdocumentsection.md) |
| --- | --- |
  
Входные параметры:

| Index | \- индекс раздела. |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс параметров раздела текстового документа.

2\. Метод добавляет новый раздел в определенное место текстового документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |