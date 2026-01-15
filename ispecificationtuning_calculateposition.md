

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) CalculatePosition - Режим расчета позиций | Scroll [ [ [ ](ispecificationtuning_calculatezone.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_blockonnewpage.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| CalculatePosition = iObject.CalculatePosition | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CalculatePosition = CalculatePosition | Установить свойство ([* ](1.md)) |
| CalculatePosition = iObject.GetCalculatePosition() | Получить свойство ([**](2.md)) |
| iObject.SetCalculatePosition (CalculatePosition) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CalculatePosition (&CalculatePosition) | Получить свойство |
| --- | --- |
| iObject->put_CalculatePosition (CalculatePosition) | Установить свойство |
  
Значения свойства:

| TRUE | \- расчет позиций автоматически (после каждой сортировки) не происходит, |
| --- | --- |
| FALSE | \- расчет позиций происходит автоматически. |
  
Примечание:

Позволяет включить или отключить расчет позиций (то есть присвоение объектам новых номеров позиций после того, как нумерация нарушилась в результате автоматической сортировки или удаления объектов).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |