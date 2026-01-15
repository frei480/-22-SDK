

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcColumnNumb - Для данного объекта спецификации по типу колонки и номеру блока получить номер колонки | Scroll [ [ [ ](ksgetspccolumntype.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetcurrentspcobject.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetspctablecolumn_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcColumnNumb](ksspecification_ksgetspccolumnnumb.md).

Синтаксис:

int ksGetSpcColumnNumb (reference spcObj,

unsigned int columnType,

unsigned int typeNumb,

unsigned int block);

Входные параметры:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| columnType | \- тип колонки, |
| ispoln | \- номер колонки данного типа, начиная с 1, |
| block | \- номер блока исполнений. |
  
Возвращаемое значение:

| номер колонки спецификации. | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Типы колонок спецификации...](ctypes.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |