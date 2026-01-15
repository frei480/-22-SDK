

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров спецификации ](bk1738516.md) RecordTypeAttrParamW - Структура записи в колонке спецификации (Unicode) | Scroll [ [ [ ](structspccolumnparam.md "К следующему разделу")](bk1738516.md "На уровень выше")](structrecordtypeattrparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksRecordTypeAttrParam](ksrecordtypeattrparam.md).

| wchar_t | attrLibName [MAX_TEXT_LENGTH] | имя файла библиотеки типов атрибутов, |
| --- | --- | --- |
| int | key1 | значения ключей атрибутов, служащих шаблонами заполнения колонки спецификации в данном разделе. |
| int | key2 |
| int | key3 |
| int | key4 |
  
Примечания:

1\. Данная структура заполняется, если тип значения в колонке спецификации - запись (SPC_RECORD).

2\. Если значение какого-либо ключа 0, то этот ключ не учитывается.

3\. При использовании ANSI следует использовать структуру параметров [RecordTypeAttrParam](structrecordtypeattrparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |