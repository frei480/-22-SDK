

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksSetSpcObjectColumnText - Установить текст в колонке определенного типа | Scroll [ [ [ ](ksspecification_kssetspcobjectcolumntextex.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_kssetspcobjectattributenumber.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksSetSpcObjectColumnText](kssetspcobjectcolumntext.md).

Синтаксис Automation:

long ksSetSpcObjectColumnText (long columnType,

long ispoln,

long block,

BSTR str);

Входные параметры:

| columnType | \- [тип колонки](ctypes.md)[,](ctypes.md) |
| --- | --- |
| ispoln | \- номер колонки данного типа, |
| block | \- номер блока исполнений, начиная с 0 (если количество исполнений больше числа колонок типа Количество), |
| str | \- строка, из которой нужно взять текст. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |