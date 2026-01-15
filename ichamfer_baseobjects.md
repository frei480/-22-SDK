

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IChamfer ](ichamfer.md) > [IChamfer - свойства ](ichamfer_propers.md) BaseObjects - Массив ребер и граней, на которых строится фаска | Scroll [ [ [ ](ichamfer_buildingtype.md "К следующему разделу")](ichamfer_propers.md "На уровень выше")](ichamfer_angle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ichamfer.md)

Тип данных: VARIANT

Синтаксис Automation:

| BaseObjects = Object.BaseObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BaseObjects = BaseObjects | Установить свойство ([* ](1.md)) |
| BaseObjects = Object.GetBaseObjects() | Получить свойство ([**](2.md)) |
| Object.SetBaseObjects( BaseObjects ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseObjects( &BaseObjects ) | Получить свойство |
| --- | --- |
| Object.put_BaseObjects( BaseObjects ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать опорный объект или массив опорных объектов, участвующих в операции фаска.

Массив объектов возвращается в виде массива SAFEARRAY объектов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |