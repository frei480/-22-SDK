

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) ksSpecification - методы | Scroll [ [ [ ](ksspecification_d3getspcobjforgeomwithlimit.md "К следующему разделу")](ksspecification.md "На уровень выше")](ksspecification.md "К предыдущему разделу") |
| --- | --- |
  
Подразделы:

[D3GetSpcObjForGeomWithLimit - Получить указатель на объект спецификации, подключенный к трехмерному компоненту (детали или подсборке) с ограничениями по номеру раздела и типу атрибута ](ksspecification_d3getspcobjforgeomwithlimit.md)

[D3GetSpcObjGeometry - Получить деталь или подсборку, подключенную к объекту спецификации ](ksspecification_d3getspcobjgeometry.md)

[D3SpcIncludePart - Добавить или изменить трехмерный компонент (деталь или подсборку) в объекте спецификации ](ksspecification_d3spcincludepart.md)

[GetSpcObjectColumnTextEx - Получить текст объекта спецификации для определенного типа колонки и исполнения в виде динамического массива TEXT_LINE_ARR ](ksspecification_getspcobjectcolumntextex.md)

[GetSpcObjectNotify - Получить источник событий для объекта спецификации ](ksspecification_getspcobjectnotify.md)

[ksAddSpcDescription - Добавить описание спецификации в указанный графический документ ](ksspecification_ksaddspcdescription.md)

[ksDeleteSpcDescription - Удалить параметры описания спецификации в указанном графическом документе ](ksspecification_ksdeletespcdescription.md)

[ksEditWindowSpcObject - Запустить окно редактирования для объекта спецификации, существующего в графическом документе ](ksspecification_kseditwindowspcobject.md)

[ksGetCurrentSpcObject - Получить указатель текущего (выделенного или редактируемого) объекта спецификации ](ksspecification_ksgetcurrentspcobject.md)

[ksGetSpcObjectSummaryCountText - Выдать отображаемый текст объекта СП для колонки количество и исполнения в виде динамического массива ](ksspecification_ksgetspcobjectsummarycounttext.md)

[ksGetSpcPropertyFill - Получить флаг Синхронизировать со свойствами компонента ](ksspecification_ksgetspcpropertyfill.md)

[ksSetSpcPropertyFill - Установить флаг Синхронизировать со свойствами компонента ](ksspecification_kssetspcpropertyfill.md)

[ksGetSpcColumnNumb - Получить номер колонки для данного объекта спецификации ](ksspecification_ksgetspccolumnnumb.md)

[ksGetSpcColumnType - Получить параметры колонки по ее номеру для данного объекта спецификации ](ksspecification_ksgetspccolumntype.md)

[ksGetSpcDescription - Получить указатель на интерфейс параметров описания спецификации для указанного документа ](ksspecification_ksgetspcdescription.md)

[ksGetSpcObjForGeom - Получить указатель на объект спецификации, подключенный к данному графическому объекту ](ksspecification_ksgetspcobjforgeom.md)

[ksGetSpcObjForGeomWithLimit - Получить указатель на объект спецификации, подключенный к данному графическому объекту с ограничениями по номеру раздела и типу атрибута ](ksspecification_ksgetspcobjforgeomwithlimit.md)

[ksGetSpcObjGeometry - Получить деталь или подсборку, подключенную к объекту спецификации ](ksspecification_ksgetspcobjgeometry.md)

[ksGetSpcObjGeometryEx - Получить деталь или подсборку, подключенную к объекту спецификации ](ksspecification_ksgetspcobjgeometryex.md)

[ksGetSpcObject - Получить указатель на объект спецификации по номеру ](ksspecification_ksgetspcobject.md)

[ksGetSpcObjectAttributeNumber - Получить номер атрибута объекта спецификации ](ksspecification_ksgetspcobjectattributenumber.md)

[ksGetSpcObjectColumnText - Получить строку с текстом из определенной колонки объекта спецификации ](ksspecification_ksgetspcobjectcolumntext.md)

[ksGetSpcObjectColumnTextAlign - Получить выравнивание для текста колонки объекта спецификации ](ksspecification_ksgetspcobjectcolumntextalign.md)

[ksGetSpcObjectNumber - Получить уникальный номер объекта спецификации ](ksspecification_ksgetspcobjectnumber.md)

[ksGetSpcObjectSummaryCount - Получить суммарное количество для одинаковых объектов ](ksspecification_ksgetspcobjectsummarycount.md)

[ksGetSpcPerformanceName - Получить отображаемое имя исполнения ](ksspecification_ksgetspcperformancename.md)

[ksGetSpcSectionName - Получить название раздела спецификации по указателю на объект спецификации ](ksspecification_ksgetspcsectionname.md)

[ksGetSpcStyleParam - Получить указатель на интерфейс параметров ksSpcStyleParam или ksSpcTuningStyleParam для указанного стиля спецификации ](ksspecification_ksgetspcstyleparam.md)

[ksGetSpcTableColumn - Получить количество колонок для стиля спецификации в текущем документе ](ksspecification_ksgetspctablecolumn.md)

[ksGetTuningSpcStyleParam - Получить параметры настройки спецификации документа ](ksspecification_ksgettuningspcstyleparam.md)

[ksGetWidthColumnSpc - Получить ширину колонки или текста в колонке ](ksspecification_ksgetwidthcolumnspc.md)

[ksSetCurrentSpcObject - Установить текущий объект спецификации либо по указателю на него, либо по его индексу ](ksspecification_kssetcurrentspcobject.md)

[ksSetSpcDescription - Установить указатель на интерфейс параметров описания спецификации для указанного документа ](ksspecification_kssetspcdescription.md)

[ksSetSpcObjectAttributeNumber - Установить номер атрибута объекта спецификации ](ksspecification_kssetspcobjectattributenumber.md)

[ksSetSpcObjectColumnText - Установить текст в колонке определенного типа ](ksspecification_kssetspcobjectcolumntext.md)

[ksSetSpcObjectColumnTextEx - Задать текст объекта спецификации для определенного типа колонки и исполнения ](ksspecification_kssetspcobjectcolumntextex.md)

[ksSetSpcObjectColumnTextAlign - Установить выравнивание для текста колонки объекта спецификации ](ksspecification_kssetspcobjectcolumntextalign.md)

[ksSetSpcPerformanceName - Установить отображаемое имя исполнения ](ksspecification_kssetspcperformancename.md)

[ksSetTuningSpcStyleParam - Установить параметры настроек спецификации документа ](ksspecification_kssettuningspcstyleparam.md)

[ksSpcChangeValue - Изменить значение компоненты с указанным номером в указанной колонке ](ksspecification_ksspcchangevalue.md)

[ksSpcCount - Установить количество деталей для определенного исполнения ](ksspecification_ksspccount.md)

[ksSpcDocLinksClear - Создать объект спецификации в графическом документе ](ksspecification_ksspcdoclinksclear.md)

[ksSpcIncludeReference - Добавить или изменить геометрию графического объекта или линию-выноску в объекте спецификации ](ksspecification_ksspcincludereference.md)

[ksSpcMassa - Заполнить дополнительную колонку масса для объекта спецификации ](ksspecification_ksspcmassa.md)

[ksSpcObjectCreate - Создать объект спецификации в графическом документе ](ksspecification_ksspcobjectcreate.md)

[ksSpcObjectEdit - Запустить режим редактирования объекта спецификации ](ksspecification_ksspcobjectedit.md)

[ksSpcObjectEnd - Завершить создание или редактирование объекта спецификации ](ksspecification_ksspcobjectend.md)

[ksSpcPosition - Установить номер позиции ](ksspecification_ksspcposition.md)

[ksSpcVisible - Установить признак видимости компонента ](ksspecification_ksspcvisible.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |