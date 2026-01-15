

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс IAttachedDocuments ](iattacheddocuments.md) > [IAttachedDocuments - методы ](iattacheddocuments_methods.md) Add - Добавить новый документ к объекту спецификации и в коллекцию | Scroll [ [ [ ](iattacheddocuments_adddocument.md "К следующему разделу")](iattacheddocuments_methods.md "На уровень выше")](iattacheddocuments_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattacheddocuments.md)

Синтаксис Automation:

LPDISPATCH Add( BSTR Name, BOOL transmit );

Синтаксис COM:

HRESULT Add ( [in] BSTR Name,

[in] BOOL transmit,

[out, retval] IAttachedDocument** Result );

Входные параметры:

| Name | \- полное имя файла присоединяемого документа, |
| --- | --- |
| transmit | \- передавать изменения в документ. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [IAttachedDocument](iattacheddocument.md) присоединенного документа. |
| --- | --- |
  
Примечание:

1\. После вызова метода Add документ будет добавлен в коллекцию.

2\. Для удаления документа из коллекции используется метод [IAttachedDocument::Delete](iattacheddocument_delete.md)

3\. После добавления нужных документов вызвать метод [ISpecificationObject::Update](ispecificationobject_update.md).

4\. В результате подключения документа в соответствующие колонки объекта спецификации автоматически будут переданы наименование и обозначение из модели или основной надписи чертежа, а также обозначение формата, на котором выполнен подключенный чертеж.

5\. Информация из подключенного документа может передаваться не только в колонки бланка спецификации, но и в дополнительные колонки. Например, в дополнительную колонку объекта может быть автоматически передана масса детали из модели или из соответствующей графы основной надписи.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |