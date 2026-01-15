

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с параметрическими переменными и связями ](cm1746868.md) > [Функции параметризации и ограничений ](parametrization_fncts_common.md) ksGetDocVariableArray - Получить массив параметрических переменных графического документа или вставки фрагмента | Scroll [ [ [ ](ksgetobjconstraints.md "К следующему разделу")](parametrization_fncts_common.md "На уровень выше")](ksgetdimensionvariablename.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetdocvariablearray_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetDocVariableArray](ksdocument2d_ksgetdocvariablearray.md).

Синтаксис:

reference ksGetDocVariableArray (reference p);

Входной параметр:

| p | \- указатель на документ или вставку фрагмента. |
| --- | --- |
  
Возвращаемое значение:

| указатель на динамический массив структур VariableParam | \- в случае успеха, |
| --- | --- |
| [0](structvariableparam.md) | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |