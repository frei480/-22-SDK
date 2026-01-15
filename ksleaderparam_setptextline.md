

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Линия - выноска ](ch1767016.md) > [Линия - выноска (Интерфейс ksLeaderParam) ](ksleaderparam.md) > [ksLeaderParam - методы ](ksleaderparam_methods.md) SetpTextline - Установить указатель на интерфейс динамического массива текста линии выноски ksDynamicArray типа TEXT_LINE_ARR | Scroll [ [ [ ](ksposleaderparam.md "К следующему разделу")](ksleaderparam_methods.md "На уровень выше")](ksleaderparam_setppolyline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksleaderparam.md)

Синтаксис Automation:

BOOL SetpTextline (LPDISPATCH pTextline);

Входной параметр:

| pTextline | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа POLYLINE_ARR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Различают четыре разных текста для линии-выноски, их строки лежат в следующей последовательности:

•текст над полкой. Если свойство [cText0](ksleaderparam_ctext0.md) = 0, то этот текст отсутствует;

•текст под полкой. Если свойство [cText1](ksleaderparam_ctext1.md) = 0, то этот текст отсутствует;

•текст над ножкой. Если свойство [cText2](ksleaderparam_ctext2.md) = 0, то этот текст отсутствует;

•текст под ножкой. Если свойство [cText3](ksleaderparam_ctext3.md) = 0, то этот текст отсутствует.

Смотрите также: [ksTextLineParam](kstextlineparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |