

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttribute ](iattribute.md) > [IAttribute - свойства ](iattribute_props.md) Value - Значение ячейки из таблицы атрибута | Scroll [ [ [ ](iattribute_values.md "К следующему разделу")](iattribute_props.md "На уровень выше")](iattribute_rowscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattribute.md)

Тип данных: VARIANT

Синтаксис Automation:

| Value = Object.Value( RowNumb, ColumnNumb ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Value = Object.GetValue( RowNumb, ColumnNumb ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Value( RowNumb, ColumnNumb, &Value ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| RowNumb (long) | \- номер строки атрибута, |
| --- | --- |
| ColumnNumb (long) | \- номер столбца атрибута. |
  
Примечание:

1\. Свойство позволяет получать значение ячейки атрибута.

2\. Для задания значения ячейки следует использовать метод [IAttribute::SetValue](iattribute_setvalue.md).

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |