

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjectColumnTextEx - Получить текст объекта спецификации для определенного типа колонки и исполнения в виде динамического массива TEXT_LINE_ARR | Scroll [ [ [ ](ksgetspcobjectcolumntextw.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjectcolumntext.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::GetSpcObjectColumnTextEx](ksspecification_getspcobjectcolumntextex.md).

Синтаксис:

reference ksGetSpcObjectColumnTextEx (reference spcObj,

unsigned int columnType,

unsigned int ispoln,

unsigned int block)

Входные параметры:

| spcObj | объект спецификации, |
| --- | --- |
| columnType | тип колонки SPC_CLM_FORMAT...SPC_CLM_USER, |
| ispoln | номер колонки данного типа, начиная с 1, |
| block | номер блока. |
  
Возвращаемое значение:

| \- динамический массив строк текста TEXT_LINE_ARR, | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае ошибки. |
  
Примечание:

Если номер блока block = 0 - число исполнений меньше количества исполнений в бланке спецификации (для групповой спецификации 2.113-75 число исполнений меньше 10).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |