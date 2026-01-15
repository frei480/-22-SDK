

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcObjectSummaryCountText - Выдать отображаемый текст объекта СП для колонки количество и исполнения в виде динамического массива | Scroll [ [ [ ](ksspecification_ksgetspcpropertyfill.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetcurrentspcobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcObjectSummaryCountText](ksgetspcobjectsummarycounttext.md).

Синтаксис Automation:

LPDISPATCH ksGetSpcObjectSummaryCountText( long spcObj, long ispoln, long block, LPDISPATCH arr );

Входные параметры:

| spcObj | \- объект спецификации, |
| --- | --- |
| ispoln | \- номер колонки типа "количество", начиная с 1 (актуально для СП типа Б ), |
| blockNumber | \- номер блока, начиная с 0 ( актуально для СП типа A). |
  
Возвращаемое значение:

| Указатель на на интерфейс [ksDynamicArray](ksdynamicarray.md) | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

•В разных разделах количество может иметь различный тип.

•В разделе Детали стандартные изделия, например, количество имеет целочисленное значение. При объединении нескольких объектов спецификации в этом случае количество суммируется.

•В разделе Материал количество строковое, и текст возвращается с объекта, у которого задано не пустое значение.

•В разделе Документация также формируется объединенное значение.

•В отличии от [ksSpecification::ksGetSpcObjectSummaryCount](ksspecification_ksgetspcobjectsummarycount.md) метод может вернуть не пустое значение для строковых колонок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |