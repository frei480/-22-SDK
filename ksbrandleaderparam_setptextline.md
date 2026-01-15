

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Линия - выноска ](ch1767016.md) > [Линия - выноска для обозначения параметров клеймения (Интерфейс ksBrandLeaderParam) ](ksbrandleaderparam.md) > [ksBrandLeaderParam - методы ](ksbrandleaderparam_methods.md) SetpTextline - Установить указатель на интерфейс динамического массива обозначения клеймения ksDynamicArray | Scroll [ [ [ ](ksmarkerleaderparam.md "К следующему разделу")](ksbrandleaderparam_methods.md "На уровень выше")](ksbrandleaderparam_setppolyline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksbrandleaderparam.md)

Синтаксис Automation:

BOOL SetpTextline (LPDISPATCH pTextline);

Входной параметр:

| pTextline | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа POLYLINE_AR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Если свойство [ksBrandLeaderParam::style1](ksbrandleaderparam_style1.md) = INDICATIN_TEXT_LINE_ARR, то динамический массив ksDynamicArray - типа TEXT_LINE_ARR (динамический массив строк текста), в остальных случаях - типа CHAR_STR_ARR (динамический массив строк символов текста клеймения).

2\. Различают три разных текста для обозначения клеймения, их строки лежат в следующей последовательности:

•текст над полкой. Если свойство [cText0](ksbrandleaderparam_ctext0.md) = 0, то этот текст отсутствует;

•текста над "ножкой". Если свойство [cText1](ksbrandleaderparam_ctext1.md) = 0, то этот текст отсутствует;

•текст под "ножкой". Если свойство свойство [cText2](ksbrandleaderparam_ctext2.md) = 0, то этот текст отсутствует.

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