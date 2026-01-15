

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IColumnInfo ](icolumninfo.md) > [IColumnInfo - свойства ](icolumninfo_props.md) ColType - Тип данных столбца | Scroll [ [ [ ](icolumninfo_defvalue.md "К следующему разделу")](icolumninfo_props.md "На уровень выше")](icolumninfo_caption.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icolumninfo.md)

Тип данных: из перечисления [ksValueTypeEnum](ksvaluetypeenum.md)

Синтаксис Automation:

| ColType = Object.ColType | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ColType = ColType | Установить свойство ([* ](1.md)) |
| ColType = Object.GetColType() | Получить свойство ([**](2.md)) |
| Object.SetColType( ColType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ColType( &ColType ) | Получить свойство, |
| --- | --- |
| Object.put_ColType( ColType ) | Установить свойство. |
  
Примечание:

1\. Свойство позволяет устанавливать и получать тип данных столбца атрибута.

2\. При выборе типа ksValueTypeString длина строки задается свойством [IColumnInfo::Range](icolumninfo_range.md) (1…4000).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |