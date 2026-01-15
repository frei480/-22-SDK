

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) SummaryCount - Суммарное количество для исполнения | Scroll [ [ [ ](ispecificationbaseobject_summarycounttext.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_spcused.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: double

Синтаксис Automation:

| SummaryCount = iObject.SummaryCount( ColumnTypeNumber, BlockNumber ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| SummaryCount = iObject.GetSummaryCount( ColumnTypeNumber, BlockNumber ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SummaryCount( ColumnTypeNumber, BlockNumber, &SummaryCount ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| ColumnTypeNumber | \- номер колонки данного типа, |
| --- | --- |
| BlockNumber | \- номер блока исполнений. |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Данное свойство возвращает суммарное значение в колонке "Количество" указанного номера колонки для одинаковых объектов указанного блока исполнений.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |