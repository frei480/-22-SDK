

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


| [API интерфейсов. Версия 7](applicate.md) > [Дерево СЧИ ](ct1473974.md) > [Интерфейс IProductDataManager ](iproductdatamanager.md) > [IProductDataManager - методы ](iproductdatamanager_methods.md) AddProductObject - Добавить объект дерева СЧИ по идентификатору | Scroll [ [ [ ](iproductdatamanager_addreferencedata.md "К следующему разделу")](iproductdatamanager_methods.md "На уровень выше")](iproductdatamanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iproductdatamanager.md)

Синтаксис Automation:

LPDISPATCH AddProductObject( IPropertyKeeper * Parent, BSTR Name, ksProductObjectTypeEnum ObjectType );

Синтаксис COM:

HRESULT AddProductObject( IPropertyKeeper * Parent, BSTR Name, ksProductObjectTypeEnum ObjectType, IPropertyKeeper * * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| Parent | \- владелец информационного объекта, |
| --- | --- |
| Name | \- имя объекта, |
| ObjectType | \- тип объекта. |
  
Примечание:

В зависимости от типа информационного объекта выбирается владелец объекта. Например, для вставок моделей и тел владелец - исполнение.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |