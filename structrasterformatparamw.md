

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров документов ](bk1829760.md) RasterFormatParamW - Структура параметров записи в растровый формат (Unicode) | Scroll [ [ [ ](structrasterparam.md "К следующему разделу")](bk1829760.md "На уровень выше")](structrasterformatparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksRasterFormatParam](ksrasterformatparam.md).

| unsigned char | format | формат растра |
| --- | --- | --- |
| unsigned char | colorBPP | глубина цвета (бит на пиксел) |
| unsigned char | greyScale | признак сохранения в оттенках серого (0 - цветной растр, >0 - оттенки серого) |
| int | extResolution | разрешение растра (0 - текущее разрешение) |
| double | extScale | масштаб |
| unsigned char | colorType | цвет вывода объектов |
| unsigned char | onlyThinLine | признак вывода всех линий тонкими (0 - установленные для объектов толщины линий, >0 - выводит все тонкими линиями) |
| wchar_t | Pages [MAX_TEXT_LENGTH] | список диапазонов выводимых страниц в формате "beg1-end1, beg2-end2, beg3-end3, ..." |
| unsigned char | rangeIndex | признак выбора стороны страниц (0 - все, 1- нечетные, 2 - четные), |
| unsigned char | multiPageOutput | признак сохранения всех листов в одном файле (0 - сохранять листы в отдельных файлах, >0 сохранять все листы в одном файле) (признак используется только для формата TIFF) |
  
[Форматы растра...](lrasterformats.md)

[Цвета вывода объектов...](lobjcolors.md)

[Глубина цвета растра...](lpalettes.md)

Примечание.

При использовании ANSI следует использовать структуру параметров [RasterFormatParam](structrasterformatparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |