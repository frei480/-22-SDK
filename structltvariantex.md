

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров системы ](bk1803366.md) LtVariantEx - Структура параметров для хранения данных некоторого типа (Unicode) | Scroll [ [ [ ](structrequestinfo.md "К следующему разделу")](bk1803366.md "На уровень выше")](structltvariant.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksLtVariant](ksltvariant.md).

| [LtVariantType](ltvarianttype.md) | vType | тип хранимых данных, |  |  |
| --- | --- | --- | --- | --- |
| short | colVisible | для спецификации: 1 - видимая колонка, 0 - невидимая колонка, |  |  |
| short | sortKey | ключ сортировки для колонки спецификации (0 - сортировки нет), |  |  |
| short | wReserved3 | параметр зарезервирован для дальнейшего использования, |  |  |
| union |  |  |  |  |
| char | chVal | символ, | ltv_Char | 1 |
| unsigned char | ucVal | байт, | ltv_Uchar | 2 |
| int | iVal | целое число, | ltv_Int | 3 |
| unsigned int | uiVal | беззнаковое целое число, | ltv_Uint | 4 |
| long | lVal | длинное целое число, | ltv_Long | 5 |
| float | fVal | вещественное число, | ltv_Float | 6 |
| double | dVal | двойное число, | ltv_Double | 7 |
| wchar_t | strVal [MAX_TEXT_LENGTH] | строка, | ltv_Str | 8 |
| short | shVal | короткое целое число. | ltv_Short | 10 |
| wchar_t | wstrVal[MAX_TEXT_LENGTH] | строка | ltv_WStr | 11 |
  
Примечание.

При использовании ANSI следует использовать структуру параметров [LtVariant](structltvariant.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |