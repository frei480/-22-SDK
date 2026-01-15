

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationBaseObjects | Scroll [ [ [ ](ispecificationbaseobjects_props.md "К следующему разделу")](spec_work.md "На уровень выше")](iattacheddocuments_adddocument.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции базовых объектов спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ISpecificationBaseObjects](ispecificationbaseobjects.md)

Описание:

Позволяет получить список базовых объектов спецификации.

Примечание:

1\. Управляет массивом интерфейсов [ISpecificationBaseObject](ispecificationbaseobject.md).

2\. Коллекция позволяет создать новые базовые объекты спецификации. Для создания нового базового объекта спецификации используется метод [Add](ispecificationbaseobjects_add.md). После вызова метода Add объект будет добавлен в коллекцию, но в документе не появится.

3\. Для отображения объекта в документе нужно задать его параметры и вызвать метод [ISpecificationObject::Update](ispecificationobject_update.md).

4\. Данный интерфейс можно получить от интерфейса описания спецификации [ISpecificationDescription](ispecificationdescription.md) с помощью свойства [ISpecificationDescription::BaseObjects](ispecificationdescription_baseobjects.md).

Подразделы:

[ISpecificationBaseObjects - свойства ](ispecificationbaseobjects_props.md)

[ISpecificationBaseObjects - методы ](ispecificationbaseobjects_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |