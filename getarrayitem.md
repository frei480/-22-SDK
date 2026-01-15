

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с динамическими массивами ](dyn_massive_fncts_common.md) GetArrayItem - Получить элемент массива | Scroll [ [ [ ](getarraytype.md "К следующему разделу")](dyn_massive_fncts_common.md "На уровень выше")](getarraycount.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](dynamic_massiv_func_example.md)

Аналог данной функции при использовании Automation - метод [ksDynamicArray::ksGetArrayItem](ksdynamicarray_ksgetarrayitem.md).

Синтаксис:

int GetArrayItem (reference p, int numb, void * value, int size);

Входные параметры:

| p | \- указатель на массив, |
| --- | --- |
| numb | \- номер элемента массива, нумерация начинается с 0, |
| size | \- длина области памяти. |
  
Входные параметры:

| value | \- указатель на область памяти, куда будет помещено значение. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |