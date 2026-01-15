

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttributeType ](iattributetype.md) > [IAttributeType - свойства ](iattributetype_props.md) ColumnInfo - Получить информацию о столбце атрибута | Scroll [ [ [ ](iattributetype_filename.md "К следующему разделу")](iattributetype_props.md "На уровень выше")](iattributetype_columnscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattributetype.md)

Тип данных: указатель на интерфейс параметров столбца атрибута [IColumnInfo](icolumninfo.md)

Синтаксис Automation:

| ColumnInfo = Object.ColumnInfo ( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| ColumnInfo = Object.GetColumnInfo( Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ColumnInfo( Index, &ColumnInfo ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (VARIANT) | \- индекс столбца. |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получать интерфейс параметров столбца атрибута.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |