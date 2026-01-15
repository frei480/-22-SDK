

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Таблица ](bb3106514.md) > [Интерфейс ITableRange ](itablerange.md) > [ITableRange - свойства ](itablerange_props.md) Cells - Массив ячеек в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](itablerange_cellsboundaries.md "К следующему разделу")](itablerange_props.md "На уровень выше")](itablerange_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itablerange.md)

Тип данных: VARIANT

Значения свойства:

|  | \- Массив SafeArray типа VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Синтаксис Automation:

| Cells = Object.Cells | Получить свойство([* ](1.md)) |
| --- | --- |
| Cells = Object.GetCells | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Cells( &Cells ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить массив ячеек SAFEARRAY. Это массив VT_DISPATCH, которые можно преобразовать в интерфейсы [ITableCell](itablecell.md). Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |