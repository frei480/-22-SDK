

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Коллекция документов ](ap2013730.md) > [Интерфейс IDocuments ](idocuments.md) > [IDocuments - методы ](idocuments_methods.md) AddNewDocumentFromTemplateEx - Создать новый документ по шаблону и добавить его в коллекцию | Scroll [ [ [ ](idocuments_addwithdefaultsettings.md "К следующему разделу")](idocuments_methods.md "На уровень выше")](idocuments_addnewdocumentfromtemplate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocuments.md)

Синтаксис Automation:

LPDISPATCH AddNewDocumentFromTemplateEx( BSTR TemplateFileName, BOOL Visible );

Синтаксис COM:

HRESULT AddNewDocumentFromTemplateEx( BSTR TemplateFileName, BOOL Visible, IKompasDocument * * Result );

Возвращаемое значение :

| указатель на интерфейс [IKompasDocument](ikompasdocument.md) |  |
| --- | --- |
  
Входные параметры:

| TemplateFileName | \- путь к файлу шаблона, |
| --- | --- |
| Visible | \- TRUE - видимый документ, FALSE - скрытый документ. |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |