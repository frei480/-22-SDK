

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjectSummaryCount - Получить суммарное количество для одинаковых объектов | Scroll [ [ [ ](ksgetspcperformancename.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjgeometryex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjectSummaryCount](ksspecification_ksgetspcobjectsummarycount.md).

Синтаксис:

double ksGetSpcObjectSummaryCount (reference spcObj,

int ispoln,

int blockNumber );

Входные параметры:

| spcObj | \- объект спецификации, |
| --- | --- |
| ispoln | \- номер колонки типа "количество", начиная с 1 (актуально для СП типа Б), |
| blockNumber | \- номер блока, начиная с 0 (актуально для СП типа A). |
  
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