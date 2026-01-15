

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationDescriptions | Scroll [ [ [ ](ispecificationdescriptions_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationcommentobjects_detach.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции описаний спецификации у документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ISpecificationDescriptions](ispecificationdescriptions.md)

Примечание:

1\. Для документа-спецификации возможно только одно описание, и оно есть всегда (т.е. добавлять и удалять нельзя).

2\. В текстовом документе описаний нет.

3\. Для остальных документов (чертеж, фрагмент, деталь и сборка) описаний может быть сколько угодно, в том числе и ни одного.

4\. При добавлении нового описания оно становится текущим.

5\. Данный интерфейс может быть получен следующими способами:

•от интерфейса документа [IKompasDocument](ikompasdocument.md) с помощью свойства [IKompasDocument::SpecificationDescriptions](ikompasdocument_specificationdescriptions.md),

•от интерфейса чертежа [IDrawingDocument](idrawingdocument.md) с помощью свойства [IDrawingDocument::ChangeListDescriptions](idrawingdocument_changelistdescriptions.md).

Подразделы:

[ISpecificationDescriptions - свойства ](ispecificationdescriptions_props.md)

[ISpecificationDescriptions - методы ](ispecificationdescriptions_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |