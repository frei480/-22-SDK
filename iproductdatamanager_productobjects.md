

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


| [API интерфейсов. Версия 7](applicate.md) > [Дерево СЧИ ](ct1473974.md) > [Интерфейс IProductDataManager ](iproductdatamanager.md) > [IProductDataManager - свойства ](iproductdatamanager_propers.md) ProductObjects - Получить массив объектов дерева СЧИ | Scroll [ [ [ ](iproductdatamanager_productobject.md "К следующему разделу")](iproductdatamanager_propers.md "На уровень выше")](iproductdatamanager_objectmetaproductinfo.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iproductdatamanager.md)

Тип данных: VARIANT

Синтаксис Automation:

| ProductObjects = Object.ProductObjects( Filter ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| ProductObjects = Object.GetProductObjects( Filter ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ProductObjects( Filter, &ProductObjects ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| long Filter | \- фильтр по типам объектов. |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Фильтр формируется из комбинации нужных типов объектов из перечисления [ksProductObjectTypeEnum](ksproductobjecttypeenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |