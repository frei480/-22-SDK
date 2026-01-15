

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров спецификации ](bk1738516.md) SpcStyleColumnParamW - Структура параметров стиля колонки спецификации (Unicode) | Scroll [ [ [ ](structspcstylesectionparam.md "К следующему разделу")](bk1738516.md "На уровень выше")](structspcstylecolumnparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksSpcStyleColumnParam](ksspcstylecolumnparam.md).

| wchar_t | nameColumn [MAX_TEXT_LENGTH] | имя колонки |
| --- | --- | --- |
| unsigned int | columnType | тип колонки спецификации |
| unsigned int | ispoln | номер колонки данного типа |
| unsigned int | typeVal | тип значения в колонке |
| unsigned char | edit | разрешение редактирования (1 - редактировать колонку в данном разделе, 0 - не редактировать колонку в данном разделе) |
| unsigned char | createSum | разрешение расчета суммы (1 - рассчитывать сумму значений в колонке, 0 - не рассчитывать сумму значений в колонке) |
| unsigned char | multiplyToCount | разрешение умножения при расчете суммы (1 - при расчете суммы умножать значения в колонке на количество, 0 - не умножать) |
| unsigned char | useForSectionTitle | признак размещения имен разделов (1 - использовать колонку для показа имени раздела, 0 - не использовать колонку для показа имени раздела) |
| unsigned char | textDn | признак размещения текста в колонке (1 - выравнивать текст в колонке по нижней строке объекта спецификации, 0 - выравнивать текст в колонке по верхней строке |
| char | rezerv[10] | служебный параметр |
| unsigned int | linkId | номер ячейки штампа для связи с данной колонкой |
| RecordTypeAttrParam | recordType | параметры записи в колонке спецификации |
| NumberTypeAttrParam | numberType | параметры числового значения в колонке спецификации |
  
[Типы колонок спецификации...](ctypes.md)

Структура параметров записи в колонке спецификации [RecordTypeAttrParamW...](structrecordtypeattrparamw.md)

Структура параметров числового значения в колонке спецификации [NumberTypeAttrParam...](structnumbertypeattrparam.md)

[Типы данных в колонках...](attypes.md)

Примечания:

1\. В качестве типа значения в колонке используются INT_ATTR_TYPE, DOUBLE_ATTR_TYPE, STRING_ATTR_TYPE и RECORD_ATTR_TYPE.

2\. В настоящее время параметр rezerv не используется.

3\. Структура recordType заполняется, если тип значения в колонке - запись (SPC_RECORD).

4\. Структура numberType заполняется для числовых значений в колонке (SPC_DOUBLE и SPC_INT).

5\. При использовании ANSI следует использовать структуру параметров [SpcStyleColumnParam](structspcstylecolumnparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |