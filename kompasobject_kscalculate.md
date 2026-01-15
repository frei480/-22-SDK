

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksCalculate - Подсчитать значение выражения | Scroll [ [ [ ](kompasobject_kscalculatereset.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksattachkompaslibrary.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksCalculate](kscalculate.md).

Синтаксис Automation:

long ksCalculate (BSTR s, double* res);

Входные параметры:

| s | \- строка с выражением, |
| --- | --- |
| res | \- результат расчета. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Поддерживаются функции и переменные:

•SIN, COS, TAN, ATAN - тригонометрические функции (аргумент в радианах),

•SIND, COSD, TAND, ATAND - тригонометрические функции (аргумент в градусах),

•SQRT, EXP, LN, ABS - корень квадратный, экспонента, натуральный логарифм, абсолютное значение.

2\. Если s = "A1 = 100", то будет заведена переменная A1 cо значением 100; переменных может быть неограниченное количество.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |