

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров документов ](bk1829760.md) AssociationViewParamW - Структура параметров ассоциативного вида (Unicode) | Scroll [ [ [ ](copyobjectparam.md "К следующему разделу")](bk1829760.md "На уровень выше")](structassociationviewparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksAssociationViewParam](ksassociationviewparam.md).

| ViewParam | viewPar | \- Параметры обычного вида, структура [ViewParam](structviewparam.md) |
| --- | --- | --- |
| wchar_t | fileName [MAX_TEXT_LENGTH] | \- Имя файла документа-модели |
| wchar_t | projectionName [TEXT_LENGTH] | \- Имя проекции (из списка проекций в документе-источнике) |
| unsigned char | viewType | \- Тип вида из [LtViewType](ltviewtype.md) (параметр только для чтения) |
| unsigned char | dimensionLayoutScaling | \- Признак масштабирования аннотационных объектов вида (только для SetObjParam) |
| unsigned char | projectionLink | \- Проекционная связь |
| unsigned char | disassembly | \- Разнести |
| long | visibleLinesStyle | \- Номер стиля отрисовки видимых ребер и очерков, если 0 - умолчательный стиль |
| long | hiddenLinesStyle | \- Номер стиля отрисовки всех невидимых линий, если 0 - умолчательный стиль |
| long | tangentEdgesStyle | \- Номер стиля отрисовки видимых линий перехода, если 0 - умолчательный стиль |
| unsigned char | hiddenLinesShow | \- Признак отрисовки невидимых линий |
| unsigned char | tangentEdgesShow | \- Признак отрисовки видимых линий перехода |
| unsigned char | projBodies | \- Признак проецирования тел |
| unsigned char | projSurfaces | \- Признак проецирования поверхностей |
| unsigned char | projThreads | \- Признак проецирования резьбы |
| unsigned char | reserve[30] | \- Резерв |
| HatchParamEx | hatchPar | \- Параметры штриховки, структура [HatchParamEx](structhatchparamex.md) (используется только в виде разрез\сечение) |
| unsigned char | sameHatch | \- Одинаковая штриховка всех деталей сборки |
| unsigned char | section | \- Признак разрез/сечение |
  
Примечание:

1\. Параметры могут быть получены с помощью метода [GetObjParam](getobjparam.md) с параметром ASSOCIATION_VIEW_PARAM.

2\. При использовании ANSI следует использовать структуру параметров [AssociationViewParam](structassociationviewparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |