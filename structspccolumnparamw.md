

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров спецификации ](bk1738516.md) SpcColumnParamW - Структура параметров колонки спецификации (Unicode) | Scroll [ [ [ ](structspcdescrparam.md "К следующему разделу")](bk1738516.md "На уровень выше")](structspccolumnparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksSpcColumnParam](ksspccolumnparam.md).

| unsigned int | columnType | тип колонки, |
| --- | --- | --- |
| unsigned int | ispoln | номер исполнения данного типа, начиная с 1, |
| unsigned int | block | номер блока, |
| unsigned int | typeVal | тип данных в колонке, |
| wchar_t | name [TEXT_LENGTH] | имя колонки. |
  
[Типы колонок спецификации...](ctypes.md)

[Типы данных в колонках...](attypes.md)

Примечание:

1\. Тип данных в колонках спецификации columnType может принимать значения: SPC_CLM_FORMAT...SPC_CLM_USER.

2\. Тип колонки спецификации typeVal может принимать значения: LINT_ATTR_TYPE, DOUBLE_ATTR_TYPE, STRING_ATTR_TYPE и RECORD_ATTR_TYPE.

3\. При использовании ANSI следует использовать структуру параметров [SpcColumnParam](structspccolumnparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |