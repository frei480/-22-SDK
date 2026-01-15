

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObjects ](ispecificationbaseobjects.md) > [ISpecificationBaseObjects - методы ](ispecificationbaseobjects_methods.md) AddWithParam - Добавить новый объект спецификации в коллекцию | Scroll [ [ [ ](ispecificationbaseobjects_copyspecificationobject.md "К следующему разделу")](ispecificationbaseobjects_methods.md "На уровень выше")](ispecificationbaseobjects_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobjects.md)

Синтаксис Automation:

LPDISPATCH AddWithParam( ISpecificationObjectCreateParam * Param, IPropertyKeeper * PropertyObject, BOOL FillText, VARIANT Geometry );

Синтаксис COM:

HRESULT AddWithParam( ISpecificationObjectCreateParam * Param, IPropertyKeeper * PropertyObject, BOOL FillText, VARIANT Geometry, ISpecificationBaseObject * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [ISpecificationBaseObject](ispecificationbaseobject.md). |
| --- | --- |
  
Входные параметры:

| Param | \- Указатель на интерфейс расширенных параметров создания объекта спецификации [ISpecificationObjectCreateParam](ispecificationobjectcreateparam.md), |
| --- | --- |
| PropertyObject | \- Указатель на интерфейс объекта, связываемого с объектом спецификации [IPropertyKeeper](ipropertykeeper.md), |
| Geometry | \- Геометрия, используемая для подсветки в документе. |
  
Выходные параметры:

| FillText | \- TRUE - заполнить тексты колонок объекта спецификации по свойствам объекта. |
| --- | --- |
  
Примечание:

1\. При передаче в функцию указателя на объект PropertyObject объект спецификации и объект будут иметь общий ключ информационного объекта. Данные будут сохраняться в общем блоке свойств в метаданных.

2\. При редактировании свойств объекта изменения будут передаваться в объект спецификации. Изменение текста объекта спецификации будет передаваться в свойства объекта.

Если объект не передается, то объект спецификации может иметь произвольную геометрию для подсветки, но тексты не будут связаны со свойствами какого-то из объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |