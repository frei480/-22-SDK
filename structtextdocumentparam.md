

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров текста ](bk1742729.md) TextDocumentParam - Структура параметров текстового документа | Scroll [ [ [ ](structtextdocumentparamw.md "К следующему разделу")](bk1742729.md "На уровень выше")](structparagraphparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksTextDocumentParam](kstextdocumentparam.md).

| unsigned char | regim | 0 - видимый режим, 1 - невидимый режим, |
| --- | --- | --- |
| char | fileName [MAX_TEXT_LENGTH] | имя файла, |
| char | comment [TEXT_LENGTH | комментарий, |
| char | author [TEXT_LENGTH] | автор, |
| [LibraryStyleParam](structlibrarystyleparam.md) | firstSheet | оформление первого листа (имя библиотеки стилей, номер стиля в библиотеке), |
| [LibraryStyleParam](structlibrarystyleparam.md) | evenSheet | оформление четных листов (имя библиотеки стилей, номер стиля в библиотеке), |
| [LibraryStyleParam](structlibrarystyleparam.md) | oddSheet | оформление нечетных листов (имя библиотеки стилей, номер стиля в библиотеке), |
| reference | arrTitleSheet | динамический массив оформлений титульных листов LIBRARY_STYLE_ARR, |
| reference | arrTailSheet | динамический массив оформлений листов заключительной части LIBRARY_STYLE_ARR, |
| unsigned char | type | тип документа из [DocType](doctype.md) (lt_DocTxtStandart или lt_DocTxtUser), |
| struct StandartSheet | stPar | параметры стандартного формата, структура [StandartSheet](structstandartsheet.md), не используется, |
| struct SheetSize | usPar | параметры нестандартного формата, структура [SheetSize](structsheetsize.md). |
  
Примечание.

При использовании Unicode следует использовать структуру параметров [TextDocumentParamW.](structtextdocumentparamw.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |