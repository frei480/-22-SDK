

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationCommentObjects | Scroll [ [ [ ](ispecificationcommentobjects_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationcolumnstyles_item.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции вспомогательных объектов спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ISpecificationCommentObjects](ispecificationcommentobjects.md)

Описание:

Позволяет получить список вспомогательных объектов спецификации.

Примечание:

1\. Управляет массивом интерфейсов [ISpecificationCommentObject](ispecificationcommentobject.md).

2\. Коллекция позволяет создать новые вспомогательные объекты спецификации. Для создания нового вспомогательного объекта спецификации используется метод [Add](ispecificationcommentobjects_add.md). После вызова метода Add объект будет добавлен в коллекцию, но в документе не появится.

3\. Для отображения объекта в документе нужно задать его параметры и вызвать метод [ISpecificationObject::Update](ispecificationobject_update.md).

4\. Методы [Attach](ispecificationcommentobjects_attach.md) и [Detach](ispecificationcommentobjects_detach.md) работают только для коллекции, взятой у базового объекта СП.

5\. Данный интерфейс можно получить от интерфейса описания спецификации [ISpecificationDescription](ispecificationdescription.md) с помощью свойства [ISpecificationDescription::CommentObjects](ispecificationdescription_commentobjects.md) и от интерфейса базового объекта спецификации [ISpecificationBaseObject](ispecificationbaseobject.md) с помощью свойства [ISpecificationBaseObject_CommentObjects](ispecificationbaseobject_commentobjects.md).

Подразделы:

[ISpecificationCommentObjects - свойства ](ispecificationcommentobjects_props.md)

[ISpecificationCommentObjects - методы ](ispecificationcommentobjects_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |