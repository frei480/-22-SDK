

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Коллекция документов ](ap2013730.md) > [Интерфейс IDocuments ](idocuments.md) > [IDocuments - свойства ](idocuments_props.md) Item - Документ, заданный по имени, ссылке или по индексу | Scroll [ [ [ ](idocuments_locktemplatessettings.md "К следующему разделу")](idocuments_props.md "На уровень выше")](idocuments_documentsynchronize.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocuments.md)

Тип данных: указатель на интерфейс документа [IKompasDocument](ikompasdocument.md)

Синтаксис Automation:

| document = iObject.Item (Index) | Получить свойство([* ](1.md)) |
| --- | --- |
| document = iObject.GetItem (Index) | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_IItem ( Index, &Document ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- Тип VARIANT, полное имя [PathName](ikompasdocument_pathname.md) документа, ссылка на документ или индекс в коллекции. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Полное имя файла документа состоит из пути, имени и расширения файла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |