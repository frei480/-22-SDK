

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров текста ](bk1742729.md) TextItemParam - Структура параметров компоненты строки текста | Scroll [ [ [ ](structtextitemparamw.md "К следующему разделу")](bk1742729.md "На уровень выше")](structtextitemfontw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksTextItemParam](kstextitemparam.md).

| int | tip | SPECIAL_SYMBOL или FONT_SYMBOL или FRACTION_TYPE или SUM_TYPE или 0, |
| --- | --- | --- |
| TextItemFont | font | параметры шрифта компоненты строки текста, |
| char | s [TEXT_LENGTH] | массив символов компоненты строки текста, |
| unsigned int | iSNumb | номер спецсимвола, или символа из произвольного шрифта, или тип отрисовки дроби, или выражения типа суммы, или 0. |
  
[Структура параметров TextItemFont...](structtextitemfont.md)

Примечание.

1\. Таблица спецсимволов размещена в файле SDK\NumbSymb.frw.

2\. При использовании Unicode следует использовать структуру параметров [TextItemParamW](structtextitemparamw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |