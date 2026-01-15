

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров спецификации ](bk1738516.md) SpcStyleSectionParamW - Структура параметров стиля раздела спецификации (Unicode) | Scroll [ [ [ ](structspcsubsectionparam.md "К следующему разделу")](bk1738516.md "На уровень выше")](structspcstylesectionparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksSpcStyleSectionParam](ksspcstylesectionparam.md).

| wchar_t | sectionName [MAX_TEXT_LENGTH] | имя раздела |
| --- | --- | --- |
| unsigned short | number | номер раздела |
| unsigned int | sortColumnType | общий тип колонки, по данным в которой производится сортировка |
| unsigned int | sortIspoln | номер колонки, по данным в которой производится сортировка |
| unsigned char | dataType | способ ввода данных (0 - ручное заполнение колонок, 1 - ручное заполнение или чтение из основной надписи подключенного документа) |
| unsigned short | sortType | тип сортировки объектов в разделе |
| reference | arrColumn | массив структур параметров стиля колонок спецификации |
| reference | arrAdditionalColumn | массив структур параметров стиля дополнительных колонок спецификации |
| char | rezerv[10] | служебный параметр |
  
[Типы сортировки объектов в разделе спецификации...](spcsorttypes.md)

Структура параметров стиля колонки спецификации [SpcStyleColumnParamW...](structspcstylecolumnparamw.md)

Примечание:

1\. В настоящее время параметр rezerv не используется.

2\. При использовании ANSI следует использовать структуру параметров [SpcStyleSectionParam](structspcstylesectionparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |