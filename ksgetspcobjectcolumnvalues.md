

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjectColumnValues - Получить массив значений для определенного типа колонки и исполнения значений для определенного типа колонки и исполнения | Scroll [ [ [ ](ksgetspcobjectnumber.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjectcolumntextalign.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

reference ksGetSpcObjectColumnVa

lues (reference spcObj,

unsigned int columnType,

unsigned int ispoln,

unsigned int block);

Входные параметры:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| columnType | \- [тип колонки](ctypes.md), |
| ispoln | \- номер колонки данного типа, начиная с 1, |
| block | \- номер блока исполнений. |
  
Возвращаемое значение:

| динамический массив типа LTVARIANT_ARR | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

Для колонки типа "запись" функция вернет массив значений записи, а для колонки, состоящей из одного элемента - массив из одного элемента соответствующего типа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |