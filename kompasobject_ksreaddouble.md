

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksReadDouble - Запросить ввод вещественного числа с контролем попадания значения в заданный интервал | Scroll [ [ [ ](kompasobject_ksreadint.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksprintpreviewwindow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ReadDouble](readdouble.md).

Синтаксис Automation:

long ksReadDouble (BSTR mess,

double defValue,

double min,

double max,

double* value);

Входные параметры:

| mess | \- строка приглашения, |
| --- | --- |
| defValue | \- предлагаемое значение по умолчанию, |
| min, max | \- интервал возможных значений. |
  
Выходной параметр:

| value | \- результат ввода. |
| --- | --- |
  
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