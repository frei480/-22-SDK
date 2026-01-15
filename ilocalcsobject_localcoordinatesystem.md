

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCSObject ](ilocalcsobject.md) > [ILocalCSObject - свойства ](ilocalcsobject_props.md) LocalCoordinateSystem - Тип параметров объекта | Scroll [ [ [ ](iplacement3d.md "К следующему разделу")](ilocalcsobject_props.md "На уровень выше")](ilocalcsobject_modelobjectparamtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcsobject.md)

Тип данных: из перечисления [ksModelObjectParamTypeEnum](ksmodelobjectparamtypeenum.md)

Синтаксис Automation:

| LocalCoordinateSystem = Object.LocalCoordinateSystem | Получить свойство ([* ](1.md)) |
| --- | --- |
| LocalCoordinateSystem = Object.GetLocalCoordinateSystem() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_LocalCoordinateSystem( &LocalCoordinateSystem ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство позволяет получить локальную систему координат объекта.

Если свойство возвращает NULL, объект создан в базовой СК объекта. Для переноса объекта в другую СК используется метод [IPart7::TransferObjects](ipart7_transferobjects.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |