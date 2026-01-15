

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationObject ](ispecificationobject.md) > [ISpecificationObject - свойства ](ispecificationobject_props.md) BlockNumberByIndex - Номер блока | Scroll [ [ [ ](ispecificationobject_columns.md "К следующему разделу")](ispecificationobject_props.md "На уровень выше")](ispecificationobject_attacheddocuments.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationobject.md)

Тип данных: long

Синтаксис Automation:

| BlockNumber = iObject.BlockNumberByIndex (index) | Получить свойство ([* ](1.md)) |
| --- | --- |
| BlockNumber = iObject.GetBlockNumberByIndex (index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BlockNumberByIndex (index, &BlockNumber) | Получить свойство |
| --- | --- |
  
Входные параметры:

| index | \- индекс объекта в общем массиве объектов спецификации. |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить номер блока объекта спецификации.

2\. Один и тот же базовый объект спецификации может быть вставлен в спецификации несколько раз в нескольких блоках.

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |