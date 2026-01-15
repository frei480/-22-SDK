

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcObjectSummaryCount - Получить суммарное количество для одинаковых объектов | Scroll [ [ [ ](ksspecification_ksgetspcperformancename.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspcobjectnumber.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcObjectSummaryCount](ksgetspcobjectsummarycount.md).

Синтаксис Automation:

double ksGetSpcObjectSummaryCount(long spcObj,

long ispoln,

long blockNumber );

Входные параметры:

| spcObj | \- объект спецификации, |
| --- | --- |
| ispoln | \- номер колонки типа "количество", начиная с 1 (актуально для СП типа Б ), |
| blockNumber | \- номер блока, начиная с 0 ( актуально для СП типа A). |
  
Возвращаемое значение:

|  | \- cуммарное количество. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |