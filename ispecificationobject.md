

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationObject | Scroll [ [ [ ](ispecificationobject_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationdescription_update.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс объекта спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[ISpecificationObject](ispecificationobject.md)

Описание:

Различаются несколько типов объектов спецификации (см. [ksSpecificationObjectTypeEnum](ksspecificationobjecttypeenum.md)). Данный интерфейс позволяет получить общие параметры для объектов спецификации и изменить общие параметры для базовых и вспомогательных объектов спецификации.

Примечание:

1\. После изменения параметров объекта спецификации требуется вызвать метод [ISpecificationObject::Update](ispecificationobject_update.md).

2\. Данный интерфейс можно получить у базового [ISpecificationBaseObject](ispecificationbaseobject.md) и вспомогательного [ISpecificationCommentObject](ispecificationcommentobject.md) объектов спецификации и через безопасный массив [ISpecificationDescription::Objects](ispecificationdescription_objects.md) для остальных типов объектов спецификации.

Подразделы:

[ISpecificationObject - свойства ](ispecificationobject_props.md)

[ISpecificationObject - методы ](ispecificationobject_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |