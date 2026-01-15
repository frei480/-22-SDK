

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjectSummaryCountText - Выдать отображаемый текст объекта СП для колонки количество | Scroll [ [ [ ](ksgetspcobjforgeom.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjectnumber.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjectSummaryCountText](ksspecification_ksgetspcobjectsummarycounttext.md).

Синтаксис:

reference ksGetSpcObjectSummaryCountText( reference spcObj,

unsigned int ispoln,

unsigned int block );

Входные параметры:

| spcObj | объект спецификации, |
| --- | --- |
| ispoln | номер колонки типа "количество", начиная с 1 (актуально для СП типа Б), |
| blockNumber | номер блока, начиная с 0 (актуально для СП типа A). |
  
Возвращаемое значение:

| Динамический массив строк текста TEXT_LINE_ARR | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае ошибки. |
  
Примечание:

– В разных разделах количество может иметь различный тип.

– В разделе Детали стандартные изделия, например, количество имеет целочисленное значение. При объединении нескольких объектов спецификации в этом случае количество суммируется.

– В разделе Материал количество строковое, и текст возвращается с объекта, у которого задано не пустое значение.

– В разделе Документация также формируется объединенное значение.

– В отличии от [ksGetSpcObjectSummaryCoun](ksgetspcobjectsummarycount.md)t метод может вернуть не пустое значение для строковых колонок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |