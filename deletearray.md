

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с динамическими массивами ](dyn_massive_fncts_common.md) DeleteArray - Удалить массив | Scroll [ [ [ ](excludearrayitem.md "К следующему разделу")](dyn_massive_fncts_common.md "На уровень выше")](createarray.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](dynamic_massiv_func_example.md)

Аналог данной функции при использовании Automation - метод [ksDynamicArray::ksDeleteArray](ksdynamicarray_ksdeletearray.md).

Синтаксис:

int DeleteArray (reference p);

Входной параметр:

| p | \- указатель на массив. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае ошибки. |
  
Примечание:

Может быть удален непустой массив, то есть перед вызовом функции DeleteArray вызывать [ClearArray](cleararray.md) необязательно.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |