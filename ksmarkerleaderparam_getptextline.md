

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Линия - выноска ](ch1767016.md) > [Линия - выноска для обозначения маркировки (Интерфейс ksMarkerLeaderParam) ](ksmarkerleaderparam.md) > [ksMarkerLeaderParam - методы ](ksmarkerleaderparam_methods.md) GetpTextline - Получить указатель на интерфейс динамического массива текста обозначения маркирования ksDynamicArray | Scroll [ [ [ ](ksmarkerleaderparam_init.md "К следующему разделу")](ksmarkerleaderparam_methods.md "На уровень выше")](ksmarkerleaderparam_getppolyline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmarkerleaderparam.md)

Получить указатель на интерфейс динамического массива текста обозначения маркирования ksDynamicArray.

Синтаксис Automation:

LPDISPATCH GetpTextline();

Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md). |
| --- | --- |
  
Примечания:

1\. Если свойство [ksMarkerLeaderParam::style1](ksmarkerleaderparam_style1.md) = INDICATIN_TEXT_LINE_ARR, то динамический массив ksDynamicArray - типа TEXT_LINE_ARR (динамический массив строк текста), в остальных случаях - типа CHAR_STR_ARR (динамический массив строк символов текста маркировки).

2\. Различают три разных текста для обозначения маркировки, их строки лежат в следующей последовательности:

•текст над полкой. Если свойство [cText0](ksmarkerleaderparam_ctext0.md) = 0, то этот текст отсутствует;

•[текста над "ножкой". Если свойство ](ksmarkerleaderparam_ctext1.md)cText1 = 0, то этот текст отсутствует;

•текст под "ножкой". Если свойство [cText2](ksmarkerleaderparam_ctext2.md) = 0, то этот текст отсутствует.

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