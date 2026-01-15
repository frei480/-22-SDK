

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


| [Структуры параметров и константы](3d_define.md) > [Константы ](bk1803360.md) > [Константы системы ](bk1808863.md) Типы объектов графического документа; соответствие интерфейсов API5 и API7 | Scroll [ [ [ ](ksobjectpropertycontroltypeenum.md "К следующему разделу")](bk1808863.md "На уровень выше")](libpathtypes.md "К предыдущему разделу") |
| --- | --- |
  
В таблице представлены типы графических объектов и соответствующие им интерфейсы API5 и API7.

| Название объекта | Идентификатор объекта | DrawingObjectTypeEnum | Старый тип | Тип параметров | Структура | Интерфейс API5 | Интерфейс API7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Неизвестный объект | ksUnknown | -1 |  |  |  |  |  |
| Все объекты | ksAllObj | 0 | ALL_OBJ |  |  |  |  |
| Отрезок | ksDrLineSeg | 1 | LINESEG_OBJ | ALLPARAM | [LineSegParam](structlinesegparam.md) | [ksLineSegParam](kslinesegparam.md) | [ILineSegment](ilinesegment.md) |
| Окружность | ksDrCircle | 2 | CIRCLE_OBJ | ALLPARAM | [CircleParam](kscircleparam.md) | [ksCircleParam](kscircleparam.md) | [ICircle](icircle.md) |
| Дуга | ksDrArc | 3 | ARC_OBJ | ALLPARAM | [ArcParam](structarcparam.md) | [ksArcByAngleParam](ksarcbyangleparam.md) | [IArc](iarc.md) |
|  |  |  |  | POINT_ARC_PARAM | [ArcParam1](structarcparam1.md) | [ksArcByPointParam](ksarcbypointparam.md) | [IArc](iarc.md) |
|  |  |  |  | ANGLE_ARC_SHEET_PARAM | [ArcParam](structarcparam.md) | [ksArcByAngleParam](ksarcbyangleparam.md) | [IArc](iarc.md) |
|  |  |  |  | ANGLE_ARC_VIEW_PARAM | [ArcParam](structarcparam.md) | [ksArcByAngleParam](ksarcbyangleparam.md) | [IArc](iarc.md) |
|  |  |  |  | POINT_ARC_SHEET_PARAM | [ArcParam1](structarcparam1.md) | [ksArcByPointParam](ksarcbypointparam.md) | [IArc](iarc.md) |
|  |  |  |  | POINT_ARC_VIEW_PARAM | [ArcParam1](structarcparam1.md) | [ksArcByPointParam](ksarcbypointparam.md) | [IArc](iarc.md) |
| Текст на чертеже | ksDrDrawText | 4 | TEXT_OBJ | ALLPARAM | [TextParam](kstextparam.md) | [ksTextParam](kstextparam.md) | [IDrawingText](idrawingtext.md) [IText](itext.md) |
|  |  |  |  | Индекс строки текста (начиная с 0) | [TextLineParam](structtextlineparam.md) | [ksTextLineParam](kstextlineparam.md) | [ITextLine](itextline.md) |
| Точка | ksDrPoint | 5 | POINT_OBJ | ALLPARAM | [PointParam](structpointparam.md) | [ksPointParam](kspointparam.md) | [IPoint](ipoint.md) |
| Штриховка | ksDrHatch | 7 | HATCH_OBJ | ALLPARAM | [HatchParam](kshatchparam.md) | [ksHatchParam](kshatchparam.md) | [IHatch](ihatch.md) [IHatchParam](ihatch.md) |
|  |  |  |  | HATCH_PARAM_EX | [HatchParam](kshatchparam.md) | [ksHatchParam](kshatchparam.md) | [Hatch](ihatch.md) [IHatchParam](ihatch.md) |
| Кривая Безье, сплайн | ksDrBezier | 8 | BEZIER_OBJ | ALLPARAM | [BezierParam](structbezierparam.md) | [ksBezierParam](ksbezierparam.md) | [IBezier](ibezier.md) |
| Линейны |  |  |  | Индекс узл кривой (начиная с 0) | [BezierPointParam](structbezierpointparam.md) | [ksBezierPointParam](ksbezierpointparam.md) | [IBezier::GetPoint](ibezier_getpoint.md) |
| Линейный размер | ksDrLDimension | 9 | LDIMENSION_OBJ | ALLPARAM | [LdimParam](structldimparam.md) | [ksLDimParam](ksldimparam.md) | [ILineDimension](ilinedimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [LDimSource](structldimsource.md) | [ksLDimSourceParam](ksldimsourceparam.md) | [ILineDimension](ilinedimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [DimDrawing](structdimdrawing.md) | [ksDimDrawingParam](ksdimdrawingparam.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| угловой размер | ksDrADimension | 10 | ADIMENSION_OBJ | ALLPARAM | [AdimParam](structadimparam.md) | [ksADimParam](ksadimparam.md) | [IArcDimension](iarcdimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [ADimSource](structadimsource.md) | [ksADimSourceParam](ksadimsourceparam.md) | [IArcDimension](iarcdimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [DimDrawing](structdimdrawing.md) | [ksDimDrawingParam](ksdimdrawingparam.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Диаметральный размер | ksDrDDimension | 13 | DDIMENSION_OBJ | ALLPARAM | [RdimParam](structrdimparam.md) | [ksRDimParam](ksrdimparam.md) | [IDiametralDimension](idiametraldimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [RDimSource](structrdimsource.md) | [ksRDimSourceParam](ksrdimsourceparam.md) | [IDiametralDimension](idiametraldimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [RDimDrawing](structrdimdrawing.md) | [ksRDimDrawingParam](ksrdimdrawingparam.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Радиальный размер | ksDrRDimension | 14 | RDIMENSION_OBJ | ALLPARAM | [RdimParam](structrdimparam.md) | [ksRDimParam](ksrdimparam.md) | [IRadialDimension](iradialdimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [RDimSource](structrdimsource.md) | [ksRDimSourceParam](ksrdimsourceparam.md) | [IRadialDimension](iradialdimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [RDimDrawing](structrdimdrawing.md) | [ksRDimDrawingParam](ksrdimdrawingparam.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Радиальный размер с изломом | ksDrRBreakDimension | 15 | RBREAKDIMENSION_OBJ | ALLPARAM | [RbreakDimParam](structrbreakdimparam.md) | [ksRBreakDimParam](ksrbreakdimparam.md) | [IBreakRadialDimension](ibreakradialdimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [RDimSource](structrdimsource.md) | [ksRDimSourceParam](ksrdimsourceparam.md) | [IBreakRadialDimension](ibreakradialdimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [RBreakDrawing](structrbreakdrawing.md) | [ksRBreakDrawingParam](ksrbreakdrawingparam.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Шероховатость | ksDrRough | 16 | ROUGH_OBJ | ALLPARAM | [RoughParam](structroughparam.md) | [ksRoughParam](ksroughparam.md) | [IRough](irough.md) |
| База | ksDrBase | 17 | BASE_OBJ | ALLPARAM | [BaseParam](structbaseparam.md) | [ksBaseParam](ksbaseparam.md) | [IBase](ibase.md) |
| Стрелка направления взгляда | ksDrWPointer | 18 | WPOINTER_OBJ | ALLPARAM | [ViewPointerParam](structviewpointerparam.md) | [ksViewPointerParam](ksviewpointerparam.md) | [IViewPointer](iviewpointer.md) |
| Линия разреза | ksDrCut | 19 | CUT_OBJ | ALLPARAM | [CutLineParam](structcutlineparam.md) | [ksCutLineParam](kscutlineparam.md) | [ICutLine](icutline.md) |
| Простая линия выноска | ksDrLeader | 20 | LEADER_OBJ | ALLPARAM | [LeaderParam](structleaderparam.md) | [ksLeaderParam](ksleaderparam.md) | [ILeader](ileader.md) |
| Линия выноска для обозначения позиции | ksDrPosLeader | 21 | POSLEADER_OBJ | ALLPARAMа | [PosLeaderParam](posleaderparam.md) | [ksPosLeaderParam](ksposleaderparam.md) | [IPositionLeader](ipositionleader.md) |
| Линия выноска для обозначения клеймения | ksDrBrandLeader | 22 | BRANDLEADER_OBJ | ALLPARAM | [BrandLeaderParam](structbrandleaderparam.md) | [ksBrandLeaderParam](ksbrandleaderparam.md) | [IBrandLeader](ibrandleader.md) |
| Линия выноска для обозначения маркирования | ksDrMarkerLeader | 23 | MARKERLEADER_OBJ | ALLPARAM | [MarkerLeaderParam](structmarkerleaderparam.md) | [ksMarkerLeaderParam](ksmarkerleaderparam.md) | [IMarkLeader](imarkleader.md) |
| Допуск формы | ksDrTolerance | 24 | TOLERANCE_OBJ | ALLPARAM | [ksTolerancePar](structkstolerancepar.md) | [ksToleranceParam](kstoleranceparam.md) | [ITolerance](itolerance.md) |
| Таблица | ksDrTable | 25 | TABLE_OBJ | ALLPARAM | нереализовано | нереализовано | I[DrawingTable](idrawingtable.md) [ITable](idrawingtable.md) |
| Контур | ksDrContour | 26 | CONTOUR_OBJ | ALLPARAM | short (стиль) | [ksContourParam](kscontourparam.md) | [IDrawingContour](idrawingcontour.md) [IContour](idrawingcontour.md) |
| Нетипизированный макроэлемент | ksDrMacro | 27 | MACRO_OBJ | ALLPARAM | нереализовано | нереализовано | [IMacroObject](imacroobject.md) |
| Линия | ksDrLine | 28 | LINE_OBJ | ALLPARAM | [LineParam](structlineparam.md) | [ksLineParam](kslineparam.md) | [ILine](iline.md) |
| Слой | ksLayer | 29 | LAYER_OBJ | ALLPARAM | [LayerParam](structlayerparam.md) | [ksLayerParam](kslayerparam.md) | [ILayer](ilayer.md) |
|  |  |  |  | VIEW_LAYER_STATE | int (состояние слоя) | [ksLtVariant](ksltvariant.md) (состояние слоя) | [ILayer](ilayer.md) |
| Вставленный фрагмент | ksDrFragment | 30 | FRAGMENT_OBJ | ALLPARAM | [InsertFragmentParamEx](structinsertfragmentparamex.md) | [ksInsertFragmentParam](ksinsertfragmentparam.md) | [IInsertionFragment](iinsertionfragment.md) |
| Полилиния | ksDrPolyline | 31 | POLYLINE_OBJ | ALLPARAM | [PolylineParamEx](structpolylineparamex.md) | [ksPolylineParam](kspolylineparam.md) | [IPolyline](ipolyline.md) |
| Эллипс | ksDrEllipse | 32 | ELLIPSE_OBJ | ALLPARAM | [EllipseParam](structellipseparam.md) | [ksEllipseParam](ksellipseparam.md) | [IEllipse](iellipse.md) |
| NURBS-кривая по полюсам | ksDrNurbs | 33 | NURBS_OBJ | ALLPARAM | [NurbsParam](structnurbsparam.md) | [ksNurbsParam](ksnurbsparam.md) | [INurbs](inurbs.md) |
|  |  |  |  | NURBS_CLAMPED_PARAM | [NurbsParam](structnurbsparam.md) | [ksNurbsParam](ksnurbsparam.md) |  |
| Дуга эллипса | ksDrEllipseArc | 34 | ELLIPSE_ARC_OBJ | ALLPARAM | [EllipseArcParam](structellipsearcparam.md) | [ksEllipseArcParam](ksellipsearcparam.md) | [IEllipseArc](iellipsearc.md) |
|  |  |  |  | POINT_ARC_PARAM | [EllipseArcParam1](structellipsearcparam1.md) | [ksEllipseArcParam1](ksellipsearcparam1.md) | [IEllipseArc](iellipsearc.md) |
| Прямоугольник | ksDrRectangle | 35 | RECTANGLE_OBJ | ALLPARAM | [RectangleParam](structrectangleparam.md) | [ksRectangleParam](ksrectangleparam.md) | [IRectangle](irectangle.md) |
| Многоугольник | ksDrRegularPolygon | 36 | REGULARPOLYGON_OBJ | ALLPARAM | [RegularPolygonParam](structregularpolygonparam.md) | [ksRegularPolygonParam](ksregularpolygonparam.md) | [IRegularPolygon](iregularpolygon.md) |
| Эквидистанта | ksDrEquid | 37 | EQUID_OBJ | ALLPARAM | [EquidistantParam](structequidistantparam.md) | [ksEquidistantParam](ksequidistantparam.md) | [IEquidistant](iequidistant.md) |
| Линейный размер с обрывом | ksDrLBreakDimension | 38 | LBREAKDIMENSION_OBJ | ALLPARAM | [LbreakDimParam](structlbreakdimparam.md) | [ksLBreakDimParam](kslbreakdimparam.md) | [IBreakLineDimension](ibreaklinedimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [LBreakDimSource](structlbreakdimsource.md) | [ksLBreakDimSource](kslbreakdimsource.md) | [IBreakLineDimension](ibreaklinedimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [BreakDimDrawing](structbreakdimdrawing.md) | [ksBreakDimDrawing](ksbreakdimdrawing.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Угловой размер с обрывом | ksDrABreakDimension | 39 | ABREAKDIMENSION_OBJ | ALLPARAM | [AbreakDimParam](structabreakdimparam.md) | [ksABreakDimParam](ksabreakdimparam.md) | [IBreakAngleDimension](ibreakangledimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [ADimSource](structadimsource.md) | [ksADimSourceParam](ksadimsourceparam.md) | [IBreakAngleDimension](ibreakangledimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [BreakDimDrawing](structbreakdimdrawing.md) | [ksBreakDimDrawing](ksbreakdimdrawing.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Размер высоты | ksDrOrdinateDimension | 40 | ORDINATEDIMENSION_OBJ | ALLPARAM | [OrdinatedDimParam](structordinateddimparam.md) | [ksOrdinatedDimParam](ksordinateddimparam.md) | [IHeightDimension](iheightdimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | [OrdinatedSource](structordinatedsource.md) | [ksOrdinatedSourceParam](ksordinatedsourceparam.md) | [IHeightDimension](iheightdimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | [OrdinatedDrawing](structordinateddrawing.md) | [ksOrdinatedDrawingParam](ksordinateddrawingparam.md) | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Фоновая заливка цветом | ksDrColorFill | 41 | COLORFILL_OBJ | ALLPARAM | long (цвет) | [ksLtVariant](ksltvariant.md) (цвет) | IColouring |
| Обозначение центра | ksDrCentreMarker | 42 | CENTREMARKER_OBJ | ALLPARAM | [CentreParam](structcentreparam.md) | [ksCentreParam](kscentreparam.md) | [ICentreMarker](icentremarker.md) [IAxisLineParam](icentremarker.md) |
| Размер длины дуги | ksDrArcDimension | 43 | ARCDIMENSION_OBJ | ALLPARAM | нереализовано | нереализовано | [IArcDimension](iarcdimension.md) |
|  |  |  |  | DIM_TEXT_PARAM | [DimText](structdimtext.md) | [ksDimTextParam](ksdimtextparam.md) | [IDimensionText](idimensiontext.md) |
|  |  |  |  | DIM_SOURSE_PARAM | нереализовано | нереализовано | [IArcDimension](iarcdimension.md) |
|  |  |  |  | DIM_DRAW_PARAM | нереализовано | нереализовано | [IDimensionParams](idimensionparams.md) |
|  |  |  |  | DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | SHEET_DIM_PARTS | [DimensionPartsParam](structdimensionpartsparam.md) | [ksDimensionPartsParam](ksdimensionpartsparam.md) |  |
|  |  |  |  | DIM_VALUE | double | [ksDoubleValue](ksdoublevalue.md) | [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) |
| Объект спецификации | не 2D объект | 44 | SPC_OBJ | ALLPARAM | [SpcObjParam](structspcobjparam.md) | [ksSpcObjParam](ksspcobjparam.md) | [ISpecificationObject](ispecificationobject.md) [ISpecificationBaseObject](ispecificationobject.md) [ISpecificationCommentObject](ispecificationobject.md) |
| Растровый объект | ksDrRaster | 45 | RASTER_OBJ | ALLPARAM | [RasterParam](structrasterparam.md) | [ksRasterParam](ksrasterparam.md) | [IRaster](iraster.md) |
| Обозначение изменения | ksDrChangeLeader | 46 | CHANGE_LEADER_OBJ | ALLPARAM | [ChangeLeaderParam](structchangeleaderparam.md) | [ksChangeLeaderParam](kschangeleaderparam.md) | [IChangeLeader](ichangeleader.md) |
| Выносной элемент | ksDrRemoteElement | 47 | REMOTE_ELEMENT_OBJ | ALLPARAM | [RemoteElementParam](remoteelementparam.md) | [ksRemoteElementParam](ksremoteelementparam.md) | [IRemoteElement](iremoteelement.md) |
| Осевая линия | ksDrAxisLine | 48 | AXISLINE_OBJ | ALLPARAM | [AxisLineParam](axislineparam.md) | [ksAxisLineParam](ksaxislineparam.md) | [IAxisLine](iaxisline.md) [IAxisLineParam](iaxisline.md) |
| Вставка OLE объекта | ksDrOLEObject | 49 | OLEOBJECT_OBJ | ALLPARAM | не реализовано | не реализовано | [IOleDrawingObject](ioledrawingobject.md) |
| Номер узла | ksDrUnitNumber | 50 | KNOTNUMBER_OBJ | ALLPARAM | не реализовано | не реализовано | [IUnitMarking](iunitmarking.md) |
| Фигурная скобка | ksDrBrace | 51 | BRACE_OBJ | ALLPARAM | не реализовано | не реализовано | [IBrace](ibrace.md) |
| Марка/Марка/позиционное обозначение с линией-выноской | ksDrMarkOnLeader | 52 | POSNUM_OBJ | ALLPARAM | не реализовано | не реализовано | [IMarkOnLeader](imarkonleader.md) |
| Марка/позиционное обозначение на линии | ksDrMarkOnLine | 53 | MARKONLDR_OBJ | ALLPARAM | не реализовано | не реализовано | [IMarkOnLine](imarkonline.md) |
| Марка/позиционное обозначение без линии-выноски | ksDrMarkInsideForm | 54 | MARKWOLDR_OBJ | ALLPARAM | не реализовано | не реализовано | [IMarkInsideForm](imarkinsideform.md) |
| Волнистая линияВолнистая | ksDrWaveLine | 55 | WAVELINE_OBJ | ALLPARAM | не реализовано | не реализовано | [IWaveLine](iwaveline.md) |
| Прямая ось | ksDrStraightAxis | 56 | DIRAXIS_OBJ | ALLPARAM | не реализовано | не реализовано | [IStraightAxis](istraightaxis.md) |
| Линия обрыва с изломами | ksDrBrokenLine | 57 | BROKENLINE_OBJ | ALLPARAM | не реализовано | не реализовано | [IBrokenLine](ibrokenline.md) |
| Круговая ось | ksDrCircleAxis | 58 | CIRCLEAXIS_OBJ | ALLPARAM | не реализовано | не реализовано | [ICircleAxis](icircleaxis.md) |
| Дуговая ось | ksDrArcAxis | 59 | ARCAXIS_OBJ | ALLPARAM | не реализовано | не реализовано | [IArcAxis](iarcaxis.md) |
| Обозначение узла в сечении | ksDrCutUnitMarking | 60 | CUTUNITMARKING | ALLPARAM | не реализовано | не реализовано | [ICutUnitMarking](icutunitmarking.md) |
| Обозначение узла | ksDrUnitMarking | 61 | UNITMARKING | ALLPARAM | не реализовано | не реализовано | [IUnitMarking](iunitmarking.md) |
| Выносная надпись к многослойным конструкциям | ksDrMultiTextLeade | 62 | MULTITEXTLEADER | ALLPARAM | не реализовано | не реализовано | [IMultiTextLeade](imultitextleader.md) |
| Вставка внешнего вида | ksDrExternalView | 63 | EXTERNALVIEW_OBJ | ALLPARAM | не реализовано | не реализовано | [IInsertionView](iinsertionview.md) |
| Аннотационный отрезок | ksDrAnnLineSeg | 64 | ANNLINESEG_OBJ | ALLPARAM | [LineSegParam](kslinesegparam.md) | [ksLineSegParam](kslinesegparam.md) | [ILineSegment](ilinesegment.md) [IAnnotativeObject](ilinesegment.md) |
| Аннотационная окружность | ksDrAnnCircle | 65 | ANNCIRCLE_OBJ | ALLPARAM | [CircleParam](kscircleparam.md) | [ksCircleParam](kscircleparam.md) | [ICircle](icircle.md) [IAnnotativeObject](icircle.md) |
| Аннотационный эллипс | ksDrAnnEllipse | 66 | ANNELLIPSE_OBJ | ALLPARAM | [EllipseParam](ksellipseparam.md) | [ksEllipseParam](ksellipseparam.md) | [IEllipse](iellipse.md) [IAnnotativeObject](iellipse.md) |
| Аннотационная дуга | ksDrAnnArc | 67 | ANNARC_OBJ | ALLPARAM | [ArcParam](structarcparam.md) | [ksArcByAngleParam](ksarcbyangleparam.md) | [IArc](iarc.md) [IAnnotativeObject](iarc.md) |
| Аннотационная дуга эллипса | ksDrAnnEllipseArc | 68 | ANNELLIPSE_ARC_OBJ | ALLPARAM | [EllipseArcParam](ksellipsearcparam.md) | [ksEllipseArcParam](ksellipsearcparam.md) | [IEllipseArc](iellipsearc.md) [IAnnotativeObject](iellipsearc.md) |
| Аннотационная полилиния | ksDrAnnPolyline | 69 | ANNPOLYLINE_OBJ | ALLPARAM | [PolylineParamEx](structpolylineparamex.md) | [ksPolylineParam](kspolylineparam.md) | [IPolyline](ipolyline.md) [IAnnotativeObject](ipolyline.md) |
| Аннотационная точка | ksDrAnnPoint | 70 | ANNPOINT_OBJ | ALLPARAM | [PointParam](kspointparam.md) | [ksPointParam](kspointparam.md) | [IPoint](ipoint.md) [IAnnotativeObject](ipoint.md) |
| Текст с аннатационной точкой привязки | ksDrAnnText | 71 | ANNTEXT_OBJ | ALLPARAM | [TextParam](kstextparam.md) | [ksTextParam](kstextparam.md) | [IDrawingText](idrawingtext.md) [IText](idrawingtext.md) [IAnnotativeObject](idrawingtext.md) |
| Мультилиния | ksDrMultiLine | 72 | MULTILINE_OBJ | ALLPARAM | не реализовано | не реализовано | [IMultiline](imultiline.md) |
| Линия разреза/сечения для СПДС | ksDrBuildingCutLine | 73 | BUILDINGCUTLINE_OBJ | ALLPARAM | [CutLineParam](structcutlineparam.md) | [ksCutLineParam](kscutlineparam.md) | [ICutLine](icutline.md) |
| Присоединенная линия выноски | ksDrAttachedLeader | 74 | ATTACHED_LEADER_OBJ | ALLPARAM | [LeaderParam](ksleaderparam.md) | [ksLeaderParam](ksleaderparam.md) | [ILeader](ileader.md) |
| Условное пересечение | ksDrConditionCrossing | 75 | CONDITIONCROSSING_OBJ | ALLPARAM | не реализовано | не реализовано | IConditionCrossing |
| Ассоциативная таблица отчета | ksReportTable | 76 | REPORTTABLE_OBJ | ALLPARAM | не реализовано | не реализовано | [IAssociationTable](iassociationtable.md) |
| Таблица исполнений | ksEmbodimentsTable | 77 | EMBODIMENTSTABLE_OBJ | ALLPARAM | не реализовано | не реализовано | [IAssociationTable](iassociationtable.md) |
| Кривая общего вида (проекционная кривая) |  | 78 | SPECIALCURVE_OBJ | ALLPARAM | не реализовано | не реализовано | [IDrawingObject](idrawingobject.md) [IDrawingObject1](idrawingobject.md) |
| Таблица параметров массива | ksArrayParamTable | 79 | ARRAYPARAMTABLE_OBJ | ALLPARAM | не реализовано | не реализовано | [IAssociationTable](iassociationtable.md) |
| NURBS-кривая по точкам | ksDrNurbsByPoints | 80 | NURBS_BY_POINTS_OBJ | ALLPARAM | не реализовано | не реализовано | [INurbsByPoints](inurbsbypoints.md) [INurbs](inurbsbypoints.md) |
| Коническая кривая | ksDrConicCurve | 81 | CONIC_CURVE_OBJ | ALLPARAM | не реализовано | не реализовано | I[ConicCurve](iconiccurve.md) |
| Круговая сетка центров | ksDrCircularCentres | 84 | CIRCULAR_CENTRES_OBJ | ALLPARAM | не реализовано | не реализовано | [ICircularCentres](icircularcentres.md) |
| Линейная сетка центров | ksDrLinearCentres | 85 | LINEAR_CENTRES_OBJ | ALLPARAM | не реализовано | не реализовано | [ILinearCentres](ilinearcentres.md) |
| Дуговая осевая линия | ksDrEllipseArcAxis | 86 | ELLIPSE_ARC_AXIS_OBJ | ALLPARAM | не реализовано | не реализовано | не реализовано |
| Cпецификация на листе | не объект 2D | 121 | SPECIFICATION_OBJ | ALLPARAM | не реализовано | не реализовано | [ISpecificationDescription::ShowOnSheet](ispecificationdescription_showonsheet.md) |
| неуказанная шероховатость | не объект 2D | 122 | SPECROUGH_OBJ | ALLPARAM | не реализовано | не реализовано | [ISpecRough](ispecrough.md) |
| Вид | ksView | 123 | VIEW_OBJ | ALLPARAM | [ViewParam](structviewparam.md) | [ksViewParam](ksviewparam.md) | [IView](iview.md) |
| Не объекты 2D |  |  |  |  |  |  |  |
| графический документ (чертеж или фрагмент) |  | 124 | DOCUMENT_OBJ | ALLPARAM | [DocumentParam](structdocumentparam.md) | [ksDocumentParam](ksdocumentparam.md) | [IKompasDocument2D](ikompasdocument2d.md) [IKompasDocument2D1](ikompasdocument2d.md) [IFragmentDocument](ikompasdocument2d.md) [IDrawingDocument](ikompasdocument2d.md) |
| технические требования |  | 125 | TECHNICALDEMAND_OBJ | ALLPARAM или TECHNICAL_DEMAND_PAR 0, 1, 2... TT_FIRST_STR reference (массив строк TEXT_LINE_ARR) | [TechnicalDemandParam](structtechnicaldemandparam.md) [ksDynamicArray](structtechnicaldemandparam.md) (массив строк TEXT_LINE_ARR) | [ksTechnicalDemandParam](kstechnicaldemandparam.md) | [ITechnicalDemand](itechnicaldemand.md) |
|  |  |  |  |  | Примечание: Массив составляют только строки, входящие в страницу (габаритный прямоугольник) технических требований с номером, заданным в TECHNICAL_DEMAND_PAR. |
| Штамп |  | 126 | STAMP_OBJ | ALLPARAM | нереализовано | нереализовано? можно использовать [ksStamp](ksstamp.md) | [IStamp](istamp.md) |
| Группа селектирования |  | 127 | SELECT_GROUP_OBJ | ALLPARAM | нереализовано | нереализовано | [ISelectionManager](iselectionmanager.md) |
| Именованная группа |  | 128 | NAME_GROUP_OBJ | ALLPARAM | нереализовано | нереализовано | [IDrawingGroup](idrawinggroup.md) |
| Рабочая группа |  | 129 | WORK_GROUP_OBJ | ALLPARAM | нереализовано | нереализовано | [IDrawingGroup](idrawinggroup.md) |
| Документ- спецификация |  | 130 | SPC_DOCUMENT_OBJ | ALLPARAM | [DocumentParam](structdocumentparam.md) | [ksDocumentParam](ksdocumentparam.md) | [ISpecificationDocument](ispecificationdocument.md) |
|  |  |  |  | DOCUMENT_SIZE | [SheetSize](structsheetsize.md) | [ksSheetSize](kssheetsize.md) | [ILayoutSheet](ilayoutsheet.md) [ISheetFormat](ilayoutsheet.md) |
|  |  |  |  | DOCUMENT_STATE | int (состояние документа) | [ksLtVariant](ksltvariant.md) (состояние документа) можно использовать [ksSpcDocument](ksspcdocument.md) | [IKompasDocument::Active](ikompasdocument_active.md) |
| Документ-модель (деталь или сборка). |  | 131 | D3_DOCUMENT_OBJ | ALLPARAM | [DocumentParam](structdocumentparam.md) | [ksDocumentParam](ksdocumentparam.md) | [IKompasDocument3D](ikompasdocument3d.md) [IKompasDocument3D1](ikompasdocument3d.md) [IPartDocument](ikompasdocument3d.md) [IAssemblyDocument](ikompasdocument3d.md) |
|  |  |  |  | DOCUMENT_STATE | int (состояние документа) | [ksLtVariant](ksltvariant.md) (состояние документа), можно использовать [IDocument3D](ksdocument3d.md) ksDocument3D | [IKompasDocument::Active](ikompasdocument_active.md) |
| Таблица изменений |  | 132 | CHANGE_LIST_OBJ | ALLPARAM | нереализовано | нереализовано | [IDrawingDocument::ChangeListDescriptions](idrawingdocument_changelistdescriptions.md) |
| Текстовый документ |  | 133 | TXT_DOCUMENT_OBJ | ALLPARAM | [TextDocumentParam](structtextdocumentparam.md) | [ksTextDocumentParam](kstextdocumentparam.md) | [ITextDocumen](itextdocument.md)t |
| Все документы |  | 134 | ALL_DOCUMENTS | константа используется при создании итератора по документам | [IApplication::Documents](iapplication_documents.md) |
| Верхняя граница типов поиска |  | 134 | MAX_TIP_SEARCH | не используется |  |  |  |
| Все объекты, которые могут входить в вид в порядке отрисовки |  | -1000 | ALL_OBJ_SHOW_ORDER | константа используется при создании итератора по объектам вида |  |
  
Примечание:

Для SHEET_ALLPARAM используются те же структуры, что и для ALLPARAM.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |