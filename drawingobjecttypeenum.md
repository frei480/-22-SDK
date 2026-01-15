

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


| [API интерфейсов. Версия 7](applicate.md) > [Константы API версии 7 ](cj1473974.md) DrawingObjectTypeEnum - Типы графических объектов | Scroll [ [ [ ](documenttypeenum.md "К следующему разделу")](cj1473974.md "На уровень выше")](documentcloseoptions.md "К предыдущему разделу") |
| --- | --- |
  
В API5 соответствует [Типам объектов и интерфейсов...](objtypes.md).

| Идентификатор объекта |  | Название объекта | Интерфейс параметров |
| --- | --- | --- | --- |
| ksUnknown | -1 | Неизвестный объект |  |
| ksAllObj | 0 | Все объекты |  |
| ksDrLineSeg | 1 | Отрезок | [ILineSegment](ilinesegment.md) |
| ksDrCircle | 2 | Окружность | [ICircle](icircle.md) |
| ksDrArc | 3 | Дуга | [IArc](iarc.md) |
| ksDrDrawText | 4 | Текст на чертеже | [IDrawingText](idrawingtext.md) |
| ksDrPoint | 5 | Точка | [IPoint](ipoint.md) |
| ksDrHatch | 7 | Штриховка | [IHatch](ihatch.md) |
| ksDrBezier | 8 | Bezier сплайн | [IBezier](ibezier.md) |
| ksDrLDimension | 9 | Линейный размер | [ILineDimension](ilinedimension.md) |
| ksDrADimension | 10 | Угловой размер | [IAngleDimension](iangledimension.md) |
| ksDrDDimension | 13 | Диаметральный размер | [IDiametralDimension](idiametraldimension.md) |
| ksDrRDimension | 14 | Радиальный размер | [IRadialDimension](iradialdimension.md) |
| ksDrRBreakDimension | 15 | Радиальный размер с изломом | [IBreakRadialDimension](ibreakradialdimension.md) |
| ksDrRough | 16 | Шероховатость | [IRough](irough.md) |
| ksDrBase | 17 | База | [IBase](ibase.md) |
| ksDrWPointer | 18 | Стрелка вида | [IViewPointer](iviewpointer.md) |
| ksDrCut | 19 | Линия разреза | [ICutLine](icutline.md) |
| ksDrLeader | 20 | Простая линия-выноска | [IBaseLeader](ibaseleader.md) |
| ksDrPosLeader | 21 | Линия-выноска для обозначения позиции | [IPositionLeader](ipositionleader.md) |
| ksDrBrandLeader | 22 | Линия-выноска для обозначения клеймения | [IBrandLeader](ibrandleader.md) |
| ksDrMarkerLeader | 23 | Линия-выноска для обозначения маркирования | [IMarkLeader](imarkleader.md) |
| ksDrTolerance | 24 | Допуск формы | [ITolerance](itolerance.md) |
| ksDrTable | 25 | Таблица | [ITable](itable.md) |
| ksDrContour | 26 | Контур | [IContour](icontour.md) |
| ksDrMacro | 27 | Нетипизированный макроэлемент | [IMacroObjec](imacroobject.md) |
| ksDrLine | 28 | Линия | [ILine](iline.md) |
| ksLayer | 29 | Слой | [ILayer](ilayer.md) |
| ksDrFragment | 30 | Вставной фрагмент | [ksFragment](ksfragment.md) |
| ksDrPolyline | 31 | Полилиния | [IPolyLine](ipolyline.md) |
| ksDrEllipse | 32 | Эллипс | [IEllipse](iellipse.md) |
| ksDrNurbs | 33 | NURBS сплайн | [INurbs](inurbs.md) |
| ksDrEllipseArc | 34 | Дуга эллипса | [IEllipseArc](iellipsearc.md) |
| ksDrRectangle | 35 | Прямоугольник | [IRectangle](irectangle.md) |
| ksDrRegularPolygon | 36 | Многоугольник | [IRegularPolygon](iregularpolygon.md) |
| ksDrEquid | 37 | Эквидистанта | [IEquidistant](iequidistant.md) |
| ksDrLBreakDimension | 38 | Линейный размер с обрывом | [IBreakLineDimension](ibreaklinedimension.md) |
| ksDrABreakDimension | 39 | Угловой размер с обрывом | [IBreakAngleDimension](ibreakangledimension.md) |
| ksDrOrdinateDimension | 40 | Размер высоты | [IHeightDimension](iheightdimension.md) |
| ksDrColorFill | 41 | Фоновая заливка цветом | [IColouring](icolouring.md) |
| ksDrCentreMarker | 42 | Обозначение центра | [ICentreMarker](icentremarker.md) |
| ksDrArcDimension | 43 | Размер длины дуги | [IArcDimension](iarcdimension.md) |
| ksDrRaster | 45 | Растровый объект | [IRaster](iraster.md) |
| ksDrChangeLeader | 46 | Обозначение изменения | [IChangeLeader](ichangeleader.md) |
| ksDrRemoteElement | 47 | Выносной элемент | [IRemoteElement](iremoteelement.md) |
| ksDrAxisLine | 48 | Осевая линия | [IAxisLine](iaxisline.md) |
| ksDrOLEObject | 49 | Вставка OLE объекта | [IOleDrawingObject](ioledrawingobject.md) |
| ksDrUnitNumber | 50 | Номер узла | [IUnitNumber](iunitnumber.md) |
| ksDrBrace | 51 | Фигурная скобка | [IBrace](ibrace.md) |
| ksDrMarkOnLeader | 52 | Марка/позиционное обозначение с линией-выноской | [IMarkOnLeader](imarkonleader.md) |
| ksDrMarkOnLine | 53 | Марка/позиционное обозначение на линии | [IMarkOnLine](imarkonline.md) |
| ksDrMarkInsideForm | 54 | Марка/позиционное обозначение без линии-выноски | [IMarkInsideForm](imarkinsideform.md) |
| ksDrWaveLine | 55 | Волнистая линия | [IWaveLine](iwaveline.md) |
| ksDrStraightAxis | 56 | Прямая ось | [IStraightAxis](istraightaxis.md) |
| ksDrBrokenLine | 57 | Линия обрыва с изломами | [IBrokenLine](ibrokenline.md) |
| ksDrCircleAxis | 58 | Круговая ось | [ICircleAxis](icircleaxis.md) |
| ksDrArcAxis | 59 | Дуговая ось | [IArcAxis](iarcaxis.md) |
| ksDrCutUnitMarking | 60 | Обозначение узла в сечении | [ICutUnitMarking](icutunitmarking.md) |
| ksDrUnitMarking | 61 | Обозначение узла | [IUnitMarking](iunitmarking.md) |
| ksDrMultiTextLeader | 62 | Выносная надпись к многослойным конструкциям | [IMultiTextLeader](imultitextleader.md) |
| ksDrExternalView | 63 | Вставка внешнего вида | [IInsertionView](iinsertionview.md) |
| ksDrAnnLineSeg | 64 | Аннотационный отрезок | [IAnnotativeObject](iannotativeobject.md) |
| ksDrAnnCircle | 65 | Аннотационная окружность | [IAnnotativeObject](iannotativeobject.md) |
| ksDrAnnEllipse | 66 | Аннотационный эллипс | [IAnnotativeObject](iannotativeobject.md) |
| ksDrAnnArc | 67 | Аннотационная дуга | [IAnnotativeObject](iannotativeobject.md) |
| ksDrAnnEllipseArc | 68 | Аннотационная дуга эллипса | [IAnnotativeObject](iannotativeobject.md) |
| ksDrAnnPolyline | 69 | Аннотационная полилиния | [IAnnotativeObject](iannotativeobject.md) |
| ksDrAnnPoint | 70 | Аннотационная точка | [IAnnotativeObject](iannotativeobject.md) |
| ksDrMultiLine | 72 | Мультилиния | [IMultiline](imultiline.md) |
| ksDrBuildingCutLine | 73 | Линия разреза/сечения для СПДС | [ICutLine](icutline.md) |
| ksDrAttachedLeader | 74 | Присоединенная линия выноски (не имеет текстов) | [ILeader](ileader.md) |
| ksDrConditionCrossing | 75 | Условное пересечение |  |
| ksReportTable | 76 | Ассоциативная таблица отчета | [IAssociationTable](iassociationtable.md) |
| ksEmbodimentsTable | 77 | Таблица иcполнений | [IAssociationTable](iassociationtable.md) |
| ksDrSpecialCurve | 78 | Кривая общего вида |  |
| ksArrayParamTable | 79 | Таблица параметров массива | [IAssociationTable](iassociationtable.md) |
| ksDrNurbsByPoints | 80 | NURBS-кривая по точкам |  |
| ksDrConicCurve | 81 | Коническая кривая |  |
| ksDrConicCurve4Point | 82 | Коническая кривая по 4 точкам и направлению |  |
| ksDrConicCurve5Point | 83 | Коническая кривая по 5 точкам |  |
| ksView | 123 | Вид | [iView](iview.md) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |