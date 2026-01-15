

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


| [Структуры параметров и константы](3d_define.md) > [Константы ](bk1803360.md) > [Константы системы ](bk1808863.md) Типы динамических массивов | Scroll [ [ [ ](sttypes.md "К следующему разделу")](bk1808863.md "На уровень выше")](datatype.md "К предыдущему разделу") |
| --- | --- |
  
|  | Для automation | Для API экспортных функций |
| --- | --- | --- |
| CHAR_STR_ARR В зависимости от [типа компиляции..](_t.md) | 1 | \- динамический массив указателей на интерфейсы [ksChar255](kschar255.md) | \- динамический массив указателей на строки символов |
| POINT_ARR | 2 | [\- динамический массив указателей на интерфейсы ](ksmathpointparam.md)[ksMathPointParam](ksmathpointparam.md) | \- динамический массив указателей на математические точки (структура [MathPointParam](structmathpointparam.md) ) |
| CURVE_PATTERN_ARR | 2 | \- динамический массив указателей на интерфейсы [ksCurvePattern](kscurvepattern.md) | \- динамический массив указателей на участки штриховой линии (структура [CurvePattern](structcurvepattern.md)) |
| TEXT_LINE_ARR | 3 | \- динамический массив указателей на интерфейсы [ksTextLineParam](kstextlineparam.md) | \- динамический массив строк текста (структура [TextLineParam](structtextlineparam.md)) |
| TEXT_ITEM_ARR | 4 | \- динамический массив указателей на интерфейсы [ksTextItemParam](kstextitemparam.md) | \- динамический массив компонент строк текста (структура [TextItemParam](structtextitemparam.md)) |
| ATTR_COLUMN_ARR | 5 | \- динамический массив указателей на интерфейсы [ksColumnInfoParam](kscolumninfoparam.md) | \- динамический массив колонок атрибутов (структура [ColumnInfo](structcolumninfo.md)) |
| USER_ARR | 6 | \- динамический пользовательский массив | \- динамический пользовательский массив |
| POLYLINE_ARR | 7 | \- динамический массив указателей на интерфейсы [ksDynamicArray](ksdynamicarray.md) типа POINT_ARR | \- динамический массив полилиний (указателей массивов POINT_ARR) |
| RECT_ARR | 8 | \- динамический массив указателей на интерфейсы [ksRectParam](ksrectparam.md) | \- динамический массив габаритных прямоугольников (структура [RectParam](structrectparam.md)) |
| LIBRARY_STYLE_ARR | 9 | \- динамический массив указателей на интерфейсы [ksLibraryStyleParam](kslibrarystyleparam.md) | \- динамический массив структур параметров для стиля в библиотеке стилей([LibraryStyleParam](structlibrarystyleparam.md) ) |
| VARIABLE_ARR | 10 | \- динамический массив указателей на интерфейсы [ksVariable](ksvariable.md) | \- динамический массив структур параметров параметрических переменных ([VariableParam](structvariableparam.md)[ )](structvariableparam.md) |
| CURVE_PATTERN_ARR_EX | 11 | \- динамический массив указателей на интерфейсы [ksCurvePattern](kscurvepatternex.md) | \- динамический массив указателей на участки штриховой линии (структура [CurvePatternEx](structcurvepatternex.md)[)](structcurvepatternex.md) |
| LIBRARY_ATTR_TYPE_ARR | 12 | \- динамический массив указателей на интерфейсы [ksLibraryAttrTypeParam](kslibraryattrtypeparam.md) | \- динамический массив структур параметров для типа атрибута в библиотеке типов атрибутов ([LibraryAttrTypeParam](structlibraryattrtypeparam.md)[)](structlibraryattrtypeparam.md) |
| NURBS_POINT_ARR | 13 | \- динамический массив указателей на интерфейсы [ksNurbsPointParam](ksnurbspointparam.md) | \- динамический массив структур точек кривой NURBS ([NurbsPointParam](structnurbspointparam.md)) |
| DOUBLE_ARR | 14 | \- динамический массив указателей на интерфейсы [ksDoubleValue](ksdoublevalue.md) | \- динамический массив значений типа double |
| CONSTRAINT_ARR | 15 | \- динамический массив указателей на интерфейсы [ksConstraintParam](ksconstraintparam.md) | \- динамический массив структур параметрических ограничений ([ConstraintParam](structconstraintparam.md)) |
| CORNER_ARR | 16 | \- динамический массив указателей на интерфейсы [ksCornerParam](kscornerparam.md) | \- динамический массив структур параметров скругленных (или усеченных) углов прямоугольников и многоугольников ([CornerParam](structcornerparam.md)) [Пример работы со структурой CornerParam и массивом CORNER_ARR](structcornerparam_example.md) |
| DOC_SPCOBJ_ARR | 17 | \- динамический массив указателей на интерфейсы [ksDocAttachedSpcParam](ksdocattachedspcparam.md) | \- динамический массив структур параметров документов, подключенных к объекту спецификации ([DocAttachedSpcParam](structdocattachedspcparam.md)) |
| SPCSUBSECTION_ARR | 18 | \- динамический массив указателей на интерфейсы [ksSpcSubSectionParam](ksspcsubsectionparam.md) | \- динамический массив структур параметров подраздела спецификации [(SpcSubSectionParam](structspcsubsectionparam.md)) |
| SPCTUNINGSEC_ARR | 19 | \- динамический массив указателей на интерфейсы [ksSpcTuningSectionParam](ksspctuningsectionparam.md) | \- динамический массив структур параметров настройки раздела спецификации ([SpcTuningSectionParam](structspctuningsectionparam.md)) |
| SPCSTYLECOLUMN_ARR | 20 | \- динамический массив указателей на интерфейсы [ksSpcStyleColumnParam](ksspcstylecolumnparam.md) | \- динамический массив структур параметров стиля колонки спецификации ([SpcStyleColumnParam](structspcstylecolumnparam.md)) |
| SPCSTYLESEC_ARR | 21 | \- динамический массив указателей на интерфейсы [ksSpcStyleSectionParam](ksspcstylesectionparam.md) | \- динамический массив структур параметров стиля разделa спецификации ([SpcStyleSectionParam](structspcstylesectionparam.md)) |
| QUALITYITEM_ARR | 22 | \- динамический массив указателей на интерфейсы [ksQualityItemParam](ksqualityitemparam.md) | \- динамический массив структур параметров интервала квалитета ([QualityItemParam](structqualityitemparam.md)) |
| LTVARIANT_ARR | 23 | \- динамический массив указателей на интерфейсы [ksLtVariant](ksltvariant.md) | \- динамический массив структур для хранения данных некоторого типа ([LtVariant](structltvariant.md)) |
| TOLERANCEBRANCH_ARR | 24 | \- динамический массив указателей на интерфейсы [ksToleranceBranch](kstolerancebranch.md) | \- динамический массив структур параметров "опоры" допуска формы ([ToleranceBranch](structtolerancebranch.md)) |
| HATCHLINE_ARR | 25 | \- динамический массив указателей на интерфейсы [ksHatchLineParam](kshatchlineparam.md) | \- динамический массив структур ([HatchLineParam](structhatchlineparam.md)) |
| TREENODEPARAM_ARR | 26 | \- динамический массив указателей на интерфейсы [ksTreeNodeParam](kstreenodeparam.md) | \- динамический массив структур узла дерева [TreeNodeParam](structtreenodeparam.md) |
| CHAR_STR_ARR_W [В зависимости от типа компиляции...](_t.md) | 27 |  | \- динамический массив указателей на строки символов. Используется в Unicode-вских структурах и функциях. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |