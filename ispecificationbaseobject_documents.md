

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) Documents - Документы, связанные с объектом спецификации | Scroll [ [ [ ](ispecificationbaseobject_draw.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_commentobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: VARIANT

Синтаксис Automation:

| Documents = iObject.Documents | Получить свойство ([* ](1.md)) |
| --- | --- |
| Documents = iObject.GetDocuments() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Documents( &Documents ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Связанными документами являются документы, в которых находится геометрия, подключенная к данному объекту, поэтому список связанных с объектом спецификации документов можно получить только для объектов в документе спецификации, в остальных документах геометрию можно подключить только из этого же документа.

2\. Свойство возвращает переменную типа VARIANT на безопасный массив имен файлов, связанных с объектом спецификации SAFEARRAY (VT_ARRAY | VT_BSTR).

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |