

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров стилей объектов ](cf1711377.md) > [Стиль линии ](cf1753270.md) > [Стиль линии (Интерфейс ksCurveStyleParam) ](kscurvestyleparam.md) > [ksCurveStyleParam - методы ](kscurvestyleparam_methods.md) SetPPattern - Установить (для прерывистой кривой) указатель на динамический массив параметров участков штриховой кривой ksDynamicArray типа CURVE_PATTERN_ARR или CURVE_PATTERN_ARR_EX | Scroll [ [ [ ](kscurvepattern.md "К следующему разделу")](kscurvestyleparam_methods.md "На уровень выше")](kscurvestyleparam_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurvestyleparam.md)

Синтаксис Automation:

BOOL SetPPattern (LPDISPATCH pPattern);

Входной параметр:

| pPattern | \- указатель на динамический массив [ksDynamicArray](ksdynamicarray.md) типа CURVE_PATTERN_ARR или CURVE_PATTERN_ARR_EX. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Типу массива CURVE_PATTERN_ARR соответствует интерфейс [ksCurvePattern](kscurvepattern.md).

Типу массива CURVE_PATTERN_ARR_EX соответствует интерфейс [ksCurvePatternEx](kscurvepatternex.md).

Смотрите также: [ksCurveStyleParam::curveType](kscurvestyleparam_curvetype.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |