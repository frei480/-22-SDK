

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Линия - выноска ](ch1767016.md) > [Линия - выноска для обозначения позиции (Интерфейс ksPosLeaderParam) ](ksposleaderparam.md) > [ksPosLeaderParam - методы ](ksposleaderparam_methods.md) GetpTextline - Получить указатель на интерфейс динамического массива текста обозначения позиции ksDynamicArray | Scroll [ [ [ ](ksposleaderparam_init.md "К следующему разделу")](ksposleaderparam_methods.md "На уровень выше")](ksposleaderparam_getppolyline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksposleaderparam.md)

Синтаксис Automation:

LPDISPATCH GetpTextline();

Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа POLYLINE_ARR. |
| --- | --- |
  
Примечания:

1\. Если свойство [ksPosLeaderParam::style](ksposleaderparam_style.md) = INDICATIN_TEXT_LINE_ARR, то динамический массив - типа TEXT_LINE_ARR (динамический массив строк текста), в остальных случаях - типа CHAR_STR_ARR (динамический массив строк обозначения позиции).

2\. Каждая строка соответствует одному номеру позиции.

Смотрите также:

[ksTextLineParam](kstextlineparam.md)

[ksChar255](kschar255.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |