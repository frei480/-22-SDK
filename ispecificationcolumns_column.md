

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumns ](ispecificationcolumns.md) > [ISpecificationColumns - свойства ](ispecificationcolumns_props.md) Column - Колонка объекта спецификации, заданная по типу, номеру и блоку | Scroll [ [ [ ](ispecificationcolumnstyles.md "К следующему разделу")](ispecificationcolumns_props.md "На уровень выше")](ispecificationcolumns_item.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumns.md)

Тип данных: указатель на интерфейс [ISpecificationColumn](ispecificationcolumn.md) колонки объекта спецификации

Синтаксис Automation:

| Column = iObject.Column( type, ColumnNumber, BlockNumber ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Column = iObject.GetColumn( type, ColumnNumber, BlockNumber ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Column( type, ColumnNumber, BlockNumber, &Column ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| type | \- тип колонки объекта спецификации из [ksSpecificationColumnTypeEnum](ksspecificationcolumntypeenum.md), |
| --- | --- |
| ColumnNumber | \- номер колонки данного типа, |
| BlockNumber | \- номер блока. |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |