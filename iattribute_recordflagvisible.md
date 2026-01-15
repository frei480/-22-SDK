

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttribute ](iattribute.md) > [IAttribute - свойства ](iattribute_props.md) RecordFlagVisible - Получить значения видимости колонок внутри записи в виде массива SAFEARRAY VT_ARRAY | VT_BOOL | Scroll [ [ [ ](iattribute_rowscount.md "К следующему разделу")](iattribute_props.md "На уровень выше")](iattribute_objects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattribute.md)

Тип данных: VARIANT типа VT_ARRAY | VT_BOOL

Синтаксис Automation:

| RecordFlagVisible = Object.RecordFlagVisible( ColumnNumb ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| RecordFlagVisible = Object.GetRecordFlagVisible( ColumnNumb ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ColumnsCount( ColumnNumb, &ColumnsCount ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| ColumnNumb | \- номер колонки записи. |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить значения видимости колонок внутри записи.

2\. Установить значения видимости колонок записи можно с помощью метода [IAttribute::SetRecordFlagVisible](iattribute_setrecordflagvisible.md).

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |