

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationCommentObjects ](ispecificationcommentobjects.md) > [ISpecificationCommentObjects - свойства ](ispecificationcommentobjects_props.md) Item - Вспомогательный объект спецификации, заданный по индексу, по уникальному идентификатору или по уникальному номеру | Scroll [ [ [ ](ispecificationcommentobjects_methods.md "К следующему разделу")](ispecificationcommentobjects_props.md "На уровень выше")](ispecificationcommentobjects_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcommentobjects.md)

Тип данных: Указатель на интерфейс [ISpecificationCommentObject](ispecificationcommentobject.md) объекта спецификации.

Синтаксис Automation:

| spcObj = iObject.Item (Index) | Получить свойство ([* ](1.md)) |
| --- | --- |
| spcObj = iObject.GetItem (Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Item (Index, &spcObj) | Получить свойство |
| --- | --- |
  
Примечание:

1\. С помощью данного свойства можно получить вспомогательный объект спецификации, заданный по индексу, по уникальному идентификатору [IKompasAPIObject::Reference](ikompasapiobject_reference.md) или уникальному номеру [ISpecificationObject::UniqueNumber](ispecificationobject_uniquenumber.md).

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |