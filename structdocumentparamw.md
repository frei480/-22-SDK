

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров документов ](bk1829760.md) DocumentParamW - Структура параметров документа (Unicode) | Scroll [ [ [ ](structlayerparam.md "К следующему разделу")](bk1829760.md "На уровень выше")](structdocumentparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksDocumentParam](ksdocumentparam.md).

| unsigned char | regim | режим (0 - видимый, 1 - "слепой"), |
| --- | --- | --- |
| unsigned char | type | [тип документа,](doctype.md) |
| wchar_t | fileName [MAX_TEXT_LENGTH] | имя файла документа, |
| wchar_t | comment [TEXT_LENGTH] | комментарий к документу, |
| wchar_t | author [TEXT_LENGTH] | автор документа, |
| SheetParW | sheet | [структура параметров оформления документов.](structsheetparw.md) |
  
Примечание:

1\. Структура параметров sheet используется для чертежей и спецификаций, т.е. когда параметр type имеет значения 1, 2, 4.

2\. При использовании ANSI следует использовать структуру параметров [DocumentParam](structdocumentparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |