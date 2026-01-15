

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров спецификации ](bk1738516.md) SpcStyleParamW - Структура параметров стиля спецификации (Unicode) | Scroll [ [ [ ](structspcstylecolumnparam.md "К следующему разделу")](bk1738516.md "На уровень выше")](structspcstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksSpcStyleParam](ksspcstyleparam.md).

| wchar_t | layoutName1 [MAX_TEXT_LENGTH] | имя файла библиотеки оформлений для первого листа спецификации |
| --- | --- | --- |
| wchar_t | layoutName2 [MAX_TEXT_LENGTH] | имя файла библиотеки оформлений для последующих листов спецификации |
| unsigned int | shtType1 | номер оформления из библиотеки для первого листа спецификации |
| unsigned int | shtType2 | номер оформления из библиотеки для последующих листов спецификации |
| unsigned char | ispolnVariant | вариант оформления спецификации (0 - простая, 1 - групповая, вариант А, 2 - групповая, вариант Б, 3 - групповая, вариант В, 4 - групповая, вариант Г) |
| unsigned char | sectionOn | деление на разделы (0 - выключено, 1- включено) |
| char | rezerv[10] | служебный параметр |
| [SpcTuningStyleParamW](structspctuningstyleparamw.md) | tuning | параметры умолчательных настроек спецификации |
| reference | arrColumn | массив структур параметров колонок [SpcStyleColumnParam](structspcstylecolumnparam.md) |
| reference | arrAdditionalColumn | массив структур параметров дополнительных колонок [SpcStyleColumnParam](structspcstylecolumnparam.md) |
| reference | arrSection | массив структур параметров разделов спецификации [SpcStyleSectionParam](structspcstylesectionparam.md) |
| unsigned char | type | формат листа бумаги (0 - стандартный, 1 - пользовательский) |
| [StandartSheet](structstandartsheet.md) | stPar | параметры листа бумаги стандартного формата |
| [SheetSize](structsheetsize.md) | usPar | параметры листа бумаги пользовательского формата |
  
Примечания:

1\. Структура stPar заполняется, если параметр type равен 1, структура usPar заполняется, если параметр type равен 0.

2\. В настоящее время параметр rezerv не используется.

3\. При использовании ANSI следует использовать структуру параметров [SpcStyleParam](structspcstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |