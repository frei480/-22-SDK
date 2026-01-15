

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) SummaryCountText - Суммарное количество для исполнения | Scroll [ [ [ ](ispecificationbaseobject_syncronizewithproperties.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_summarycount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: Указатель на интерфейс [IText](itext.md)

Синтаксис Automation:

| SummaryCountText = Object.TemplatePath( ColumnTypeNumber, BlockNumber ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| SummaryCountText = Object.GetSummaryCountText( ColumnTypeNumber, BlockNumber ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SummaryCountText( DocumentType, DocumentTypeId, &SummaryCountText ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| ColumnTypeNumber | \- номер колонки количество, |
| --- | --- |
| BlockNumber | \- номер блока исполнений. |
  
Примечание:

•В разных разделах количество может иметь различный тип.

•В разделе Детали, стандартные изделия, например, имеют целочисленное значение. При объединении нескольких объектов спецификации в этом случае количество суммируется.

•В разделе Материал количество строковое, и текст возвращается с объекта, у которого задано не пустое значение.

•В разделе Документация также формируется объединенное значение.

В отличие от [ISpecificationBaseObject::SummaryCount](ispecificationbaseobject_summarycount.md) метод может вернуть не пустое значение для строковых колонок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |