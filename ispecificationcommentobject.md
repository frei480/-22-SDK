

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationCommentObject | Scroll [ [ [ ](ispecificationcommentobject_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationcolumnstyle_valuetype.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс вспомогательного объекта спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[ISpecificationObject](ispecificationobject.md)

[ISpecificationCommentObject](ispecificationcommentobject.md)

Описание:

Интерфейс позволяет получить и изменить параметры вспомогательного объекта спецификации. В отличие от базового для вспомогательного объекта не предусмотрены сервисные функции, выполнение которых обеспечивает спецификация. Вспомогательные объекты не сортируются автоматически и т.д. Вспомогательные объекты рекомендуется использовать для выполнения таких приемов оформления спецификации, которые не могут быть обеспечены вводом базовых объектов. Например, при помощи вспомогательного объекта спецификации можно ввести произвольный текст (комментарий) в таблицу спецификации или создать пустую строку в середине раздела.

Примечание:

1\. После изменения параметров объекта спецификации требуется вызвать метод [ISpecificationObject::Update](ispecificationobject_update.md).

2\. Данный интерфейс можно получить у коллекции базовых объектов спецификации [ISpecificationCommentObjects](ispecificationcommentobjects.md).

Подразделы:

[ISpecificationCommentObject - свойства ](ispecificationcommentobject_props.md)

[ISpecificationCommentObject - методы ](ispecificationcommentobject_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |