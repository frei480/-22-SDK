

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObjects ](ispecificationbaseobjects.md) > [ISpecificationBaseObjects - методы ](ispecificationbaseobjects_methods.md) Add - Добавить новый базовый объект спецификации в коллекцию | Scroll [ [ [ ](ispecificationbaseobjects_addwithparam.md "К следующему разделу")](ispecificationbaseobjects_methods.md "На уровень выше")](ispecificationbaseobjects_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobjects.md)

Синтаксис Automation:

LPDISPATCH Add (long Section, double AttrNumb);

Синтаксис COM:

HRESULT Add ([in] long Section,

[in] double AttrNumb,

[out, retval] ISpecificationBaseObject** Result);

Входные параметры:

| Section | \- номер раздела, |
| --- | --- |
| AttrNumb | \- номер атрибута. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс [ISpecificationBaseObject](ispecificationbaseobject.md) базового объекта спецификации. |
| --- | --- |
  
Примечание:

1\. После вызова метода Add объект будет добавлен в коллекцию, но в документе не появится. Для отображения объекта в документе нужно задать его параметры и вызвать метод [ISpecificationObject::Update](ispecificationobject_update.md).

2\. Объект c номером раздела 0.0. добавить нельзя. Нужно добавлять объект спецификации в существующий раздел. Затем с помощью [ISpecificationObject::AdditionalSection](ispecificationobject_additionalsection.md) переносить в дополнительный раздел.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |