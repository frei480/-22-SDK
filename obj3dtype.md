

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


| [Структуры параметров и константы](3d_define.md) > [Константы ](bk1803360.md) > [Прочие ](bk1944694.md) > [3D ](bk1944689.md) Obj3dType (ksObj3dTypeEnum) - Типы объектов документа-модели; соответствие интерфейсов API 5 и API 7 | Scroll [ [ [ ](errortype3d.md "К следующему разделу")](bk1944689.md "На уровень выше")](kscontour3dbuildingtypetypeenum.md "К предыдущему разделу") |
| --- | --- |
  
В таблице представлены идентификаторы объектов для интерфейсов API 5 и API 7.

| Идентификатор объекта | Название объекта | Интерфейс параметров API 5 | Интерфейс параметров API 7 |
| --- | --- | --- | --- |
| o3d_unknown | 0 | неизвестный (включает все объекты) |  |  |
| o3d_planeXOY | 1 | плоскость XOY | ksDefaultObject | [IPlane3D](iplane3d.md) |
| o3d_planeXOZ | 2 | плоскость XOZ | ksDefaultObject | [IPlane3D](iplane3d.md) |
| o3d_planeYOZ | 3 | плоскость YOZ | ksDefaultObject | [IPlane3D](iplane3d.md) |
| o3d_pointCS | 4 | точка начала системы координат | ksDefaultObject | [IModelObject](imodelobject.md) |
| Элементы детали |  |
| o3d_sketch | 5 | эскиз | [ksSketchDefinition](kssketchdefinition.md) | [ISketch](isketch.md) |
| o3d_face | 6 | поверхность | [ksFaceDefinition](ksfacedefinition.md) | [IFace](iface.md) |
| o3d_edge | 7 | ребро | [ksEdgeDefinition](ksedgedefinition.md) | [IEdge](iedge.md) |
| o3d_vertex | 8 | вершина | [ksVertexDefinition](ksvertexdefinition.md) | [IVertex](ivertex.md) |
| Конструктивные элементы |  |
| o3d_axis2Planes | 9 | ось по двум плоскостям | [ksAxis2PlanesDefinition](ksaxis2planesdefinition.md) | [IAxis3DBy2Planes](iaxis3dby2planes.md) |
| o3d_axis2Points | 10 | ось по двум точкам | [ksAxis2PointsDefinition](ksaxis2pointsdefinition.md) | [IAxis3DBy2Points](iaxis3dby2points.md) |
| o3d_axisConeFace | 11 | ось конической грани | [ksAxisConefaceDefinition](ksaxisconefacedefinition.md) | [IAxis3DByConeface](iaxis3dbyconeface.md) |
| o3d_axisEdge | 12 | ось, проходящая через ребро | [ksAxisEdgeDefinition](ksaxisedgedefinition.md) | [IAxis3DByEdge](iaxis3dbyedge.md) |
| o3d_axisOperation | 13 | ось операции | [ksAxisOperationsDefinition](ksaxisoperationsdefinition.md) | [IAxis3DByOperation](iaxis3dbyoperation.md) |
| o3d_planeOffset | 14 | смещённая плоскость | [ksPlaneOffsetDefinition](ksplaneoffsetdefinition.md) | [IPlane3DByOffset](iplane3dbyoffset.md) |
| o3d_planeAngle | 15 | плоскость под углом | [ksPlaneAngleDefinition](ksplaneangledefinition.md) | [IPlane3DByAngle](iplane3dbyangle.md) |
| o3d_plane3Points | 16 | плоскость по 3-м точкам | [ksPlane3PointsDefinition](ksplane3pointsdefinition.md) | [IPlane3DBy3Points](iplane3dby3points.md) |
| o3d_planeNormal | 17 | нормальная плоскость | [ksPlaneNormalToSurfaceDefinition](ksplanenormaltosurfacedefinition.md) | [IPlane3DNormalToSurface](iplane3dnormaltosurface.md) |
| o3d_planeTangent | 18 | касательная плоскость | [ksPlaneTangentToSurfaceDefinition](ksplanetangenttosurfacedefinition.md) | [IPlane3DTangentToFace](iplane3dtangenttoface.md) |
| o3d_planeEdgePoint | 19 | плоскость через ребро и вершину | [ksPlaneEdgePointDefinition](ksplaneedgepointdefinition.md) | [IPlane3DByEdgeAndPoint](iplane3dbyedgeandpoint.md) |
| o3d_planeParallel | 20 | плоскость через вершину параллельно другой плоскости | [ksPlaneParallelDefinition](ksplaneparalleldefinition.md) | [IPlane3DParallelByPoint](iplane3dparallelbypoint.md) |
| o3d_planePerpendicular | 21 | плоскость через вершину перпендикулярно ребру | [ksPlanePerpendicularDefinition](ksplaneperpendiculardefinition.md) | [IPlane3DPerpendicularByEdge](iplane3dperpendicularbyedge.md) |
| o3d_planeLineToEdge | 22 | плоскость через ребро параллельно /перпендикулярно другому ребру | [ksPlaneLineToEdgeDefinition](ksplanelinetoedgedefinition.md) | [IPlane3DBy2Edge](iplane3dby2edge.md) |
| o3d_planeLineToPlane | 23 | плоскость через ребро параллельно /перпендикулярно грани | [ksPlaneLineToPlaneDefinition](ksplanelinetoplanedefinition.md) | [IPlane3DByEdgeAndPlane](iplane3dbyedgeandplane.md) |
| o3d_baseExtrusion | 24 | базовая операция выдавливания | [ksBaseExtrusionDefinition](ksbaseextrusiondefinition.md) | [IExtrusion](iextrusion.md) |
| o3d_bossExtrusion | 25 | приклеивание выдавливанием | [ksBossExtrusionDefinition](ksbossextrusiondefinition.md) | [IExtrusion](iextrusion.md) |
| o3d_cutExtrusion | 26 | вырезать выдавливанием | [ksCutExtrusionDefinition](kscutextrusiondefinition.md) | [ICutExtrusion](icutextrusion.md) |
| o3d_baseRotated | 27 | базовая операция вращения | [ksBaseRotatedDefinition](ksbaserotateddefinition.md) | [IRotated](irotated.md) |
| o3d_bossRotated | 28 | приклеивание вращением | [ksBossRotatedDefinition](ksbossrotateddefinition.md) | [IRotated](irotated.md) |
| o3d_cutRotated | 29 | вырезать вращением | [ksCutRotatedDefinition](kscutrotateddefinition.md) | [ICutRotated](icutrotated.md) |
| o3d_baseLoft | 30 | базовая операция по сечениям | [ksBaseLoftDefinition](ksbaseloftdefinition.md) | [ILoft](iloft.md) |
| o3d_bossLoft | 31 | приклеивание по сечениям | [ksBossLoftDefinition](ksbossloftdefinition.md) | [ILoft](iloft.md) |
| o3d_cutLoft | 32 | вырезать по сечениям | [ksCutLoftDefinition](kscutloftdefinition.md) | [ILoft](iloft.md) |
| o3d_chamfer | 33 | операция "фаска" | [ksChamferDefinition](kschamferdefinition.md) | [IChamfer](ichamfer.md) |
| o3d_fillet | 34 | операция "скругление" | [ksFilletDefinition](ksfilletdefinition.md) | [IFillet](ifillet.md) |
| o3d_meshCopy | 35 | операция копирования по сетке | [ksMeshCopyDefinition](ksmeshcopydefinition.md) | [ILinearPattern](ilinearpattern.md) |
| o3d_circularCopy | 36 | операция копирования по концентрической сетке | [ksCircularCopyDefinition](kscircularcopydefinition.md) | [ICircularPattern](icircularpattern.md) |
| o3d_curveCopy | 37 | операция копирования по кривой | [ksCurveCopyDefinition](kscurvecopydefinition.md) | [IPathPattern](ipathpattern.md) |
| o3d_circPartArray | 38 | операция массив по концентрической сетке для сборки | [ksCircularPartArrayDefinition](kscircularpartarraydefinition.md) | [ICircularPattern](icircularpattern.md) |
| o3d_meshPartArray | 39 | операция массив по сетке для сборки | [ksMeshPartArrayDefinition](ksmeshpartarraydefinition.md) | [ILinearPattern](ilinearpattern.md) |
| o3d_curvePartArray | 40 | операция массив по кривой для сборки | [ksCurvePartArrayDefinition](kscurvepartarraydefinition.md) | [IPathPattern](ipathpattern.md) |
| o3d_derivPartArray | 41 | операция массив по образцу для сборки | [ksDerivativePartArrayDefinition](ksderivativepartarraydefinition.md) | [IDerivedPattern](iderivedpattern.md) |
| o3d_incline | 42 | операция "уклон" | [ksInclineDefinition](ksinclinedefinition.md) | [IIncline](iincline.md) |
| o3d_shellOperation | 43 | операция "оболочка" | [ksShellDefinition](ksshelldefinition.md) | [IShell](ishell.md) |
| o3d_ribOperation | 44 | операция "ребро жесткости" | [ksRibDefinition](ksribdefinition.md) | [IRib](irib.md) |
| o3d_baseEvolution | 45 | кинематическая операция | [ksBaseEvolutionDefinition](ksbaseevolutiondefinition.md) | [IEvolution](ievolution.md) |
| o3d_bossEvolution | 46 | приклеить кинематически | [ksBossEvolutionDefinition](ksbossevolutiondefinition.md) | [IEvolution](ievolution.md) |
| o3d_cutEvolution | 47 | вырезать кинематически | [ksCutEvolutionDefinition](kscutevolutiondefinition.md) | [IEvolution](ievolution.md) |
| o3d_mirrorOperation | 48 | операция "зеркальный массив" | [ksMirrorCopyDefinition](ksmirrorcopydefinition.md) | [IMirrorPattern](imirrorpattern.md) |
| o3d_mirrorAllOperation | 49 | операция "зеркально отразить все" | [ksMirrorCopyAllDefinition](ksmirrorcopyalldefinition.md) | [IMirrorPattern](imirrorpattern.md) |
| o3d_cutByPlane | 50 | операция "сечение поверхностью" | [ksCutByPlaneDefinition](kscutbyplanedefinition.md) | [ICut](icut.md) |
| o3d_cutBySketch | 51 | операция "сечение эскизом" | [ksCutBySketchDefinition](kscutbysketchdefinition.md) | [ICut](icut.md) |
| o3d_holeOperation | 52 | отверстие |  |  |
| Кривые |  |
| o3d_polyline | 53 | ломаная | [ksPolyLineDefinition](kspolylinedefinition.md) | [IPolyLine](ipolyline.md) |
| o3d_conicSpiral | 54 | коническая спираль | [ksConicSpiralDefinition](ksconicspiraldefinition.md) | [IConicSpiral3D](iconicspiral3d.md) |
| o3d_spline | 55 | сплайн | [ksSplineDefinition](kssplinedefinition.md) | [ISpline3D](ispline3d.md) |
| o3d_cylindricSpiral | 56 | цилиндрическая спираль | [ksCylindricSpiralDefinition](kscylindricspiraldefinition.md) | [ICylindricSpiral3D](icylindricspiral3d.md) |
| o3d_importedSurface | 57 | импортирванная поверхность | [ksImportedSurfaceDefinition](ksimportedsurfacedefinition.md) | [IImportedSurface](iimportedsurface.md) |
| o3d_thread | 58 | условное изображение резьбы | [ksThreadDefinition](ksthreaddefinition.md) | [IThread](ithread.md) |
| o3d_EvolutionSurface | 59 | кинематическая поверхность | [ksEvolutionSurfaceDefinition](ksevolutionsurfacedefinition.md) | [IEvolution](ievolution.md) |
| o3d_ExtrusionSurface | 60 | поверхность выдавливания | [ksExtrusionSurfaceDefinition](ksextrusionsurfacedefinition.md) | [IExtrusionSurface](iextrusionsurface.md) |
| o3d_RotatedSurface | 61 | поверхность вращения | [ksRotatedSurfaceDefinition](ksrotatedsurfacedefinition.md) | [IRotatedSurface](irotatedsurface.md) |
| o3d_LoftSurface | 62 | поверхность по сечениям | [ksLoftSurfaceDefinition](ksloftsurfacedefinition.md) | [ILoft](iloft.md) |
| o3d_MacroObject | 63 | макроэлемент 3D | [ksMacro3DDefinition](ksmacro3ddefinition.md) | [IMacroObject3D](imacroobject3d.md) |
| o3d_UnionComponents | 64 | операция объединения компонентов | [ksUnionComponentsDefinition](ksunioncomponentsdefinition.md) | [IUnionComponents](iunioncomponents.md) |
| o3d_MoldCavity | 65 | операция вычитания компонентов | [ksMoldCavityDefinition](ksmoldcavitydefinition.md) | [IMoldCavity](imoldcavity.md) |
| o3d_planeMiddle | 66 | средняя плоскость | [ksPlaneMiddleDefinition](ksplanemiddledefinition.md) | [IPlane3DMiddle](iplane3dmiddle.md) |
| o3d_controlPoint | 67 | контрольная точка | [ksControlPointDefinition](kscontrolpointdefinition.md) | [IControlPoint](icontrolpoint.md) |
| o3d_conjunctivePoint | 68 | присоединительная точка | [ksConjunctivePointDefinition](ksconjunctivepointdefinition.md) | [IConjunctivePoint](iconjunctivepoint.md) |
| o3d_aggregate | 69 | Булева операция | [ksAggregateDefinition](ksaggregatedefinition.md) | [IBoolean](iboolean.md) |
| o3d_point3D | 70 | Конструктивная 3D точка |  | [IPoint3D](ipoint3d.md) |
| o3d_axisOX | 71 | Ось OX | ksDefaultObject | [IAxis3D](iaxis3d.md) |
| o3d_axisOY | 72 | Ось OY | ksDefaultObject | [IAxis3D](iaxis3d.md) |
| o3d_axisOZ | 73 | Ось OZ | ksDefaultObject | [IAxis3D](iaxis3d.md) |
| o3d_sheetMetalBody | 74 | Листовое тело |  | [ISheetMetalBody](isheetmetalbody.md) |
| o3d_sheetMetalBend | 75 | Сгиб |  | [ISheetMetalBend](isheetmetalbend.md) |
| o3d_sheetMetalLineBend | 76 | Сгиб по линии |  | [ISheetMetalLineBend](isheetmetallinebend.md) |
| o3d_sheetMetalHole | 77 | Элемент листового тела "отверстие" |  | [ISheetMetalHole](isheetmetalhole.md) |
| o3d_sheetMetalCut | 78 | Элемент листового тела "вырез" |  | [ISheetMetalCut](isheetmetalcut.md) |
| o3d_UnHistoried | 79 | Операция без истории |  |  |
| o3d_baselineDimension3D | 80 | Линейный размер 3D (от отрезка до точки) |  | [IBaseLineDimension3D](ibaselinedimension3d.md) |
| o3d_lineDimension3D | 81 | Линейный размер 3D (на плоскости) |  | [ILineDimension3D](ilinedimension3d.md) |
| o3d_radialDimension3D | 82 | Радиальный размер 3D |  | [IRadialDimension3D](iradialdimension3d.md) |
| o3d_diametralDimension3D | 83 | Диаметральный размер 3D |  | [IDiametralDimension3D](idiametraldimension3d.md) |
| o3d_angleDimension3D | 84 | Угловой размер 3D |  | [IAngleDimension3D](iangledimension3d.md) |
| o3d_localCoordinateSystem | 85 | Локальная система координат |  | [ILocalCoordinateSystem](ilocalcoordinatesystem.md) |
| o3d_leader3D | 86 | Линия-выноска 3D |  | [ILeader](ileader.md) |
| o3d_markLeader3D | 87 | Знак маркировки 3D |  | [IMarkLeader](imarkleader.md) |
| o3d_rough3D | 88 | Обозначение 3D шероховатости |  | [IRough3D](irough3d.md) |
| o3d_positionLeader3D | 89 | Обозначение позиции 3D |  | [IPositionLeader](ipositionleader.md) |
| o3d_brandLeader3D | 90 | Знак клеймения 3D |  | [IBrandLeader](ibrandleader.md) |
| o3d_base3D | 91 | Обозначение 3D базы |  | [IBase3D](ibase3d.md) |
| o3d_tolerance3D | 92 | Допуск формы 3D |  | [ITolerance3D](itolerance3d.md) |
| o3d_SplitLine | 93 | Линия разъема |  | [ISplitLine](isplitline.md) |
| o3d_SurfacePatch | 94 | Заплатка |  | [ISurfacePatch](isurfacepatch.md) |
| o3d_FaceRemover | 95 | Операция удаления граней |  | [IFaceRemover](ifaceremover.md) |
| o3d_SurfaceSewer | 96 | Операция сшивки поверхностей |  | [ISurfaceSewer](isurfacesewer.md) |
| o3d_NurbsSurface | 97 | NURBS-поверхность |  | [INurbsSurface](inurbssurface.md) |
| o3d_SurfacesIntersectionCurve | 98 | Кривая пересечения поверхностей |  | [ISurfacesIntersectionCurve](isurfacesintersectioncurve.md) |
| o3d_lastEntityElement | 99 | Всегда последний из Entity!!! |  |  |
| Элементы, не являющиеся Entity |  |
| o3d_variable | 100 | параметрическая переменная | [ksVariable](ksvariable.md) | [IVariable7](ivariable7.md) |
| o3d_placement | 101 | местоположение | [ksPlacement](ksplacement.md) | [IPlacement3D](iplacement3d.md) |
| o3d_entityCollection | 102 | Массив трехмерных объектов | [ksEntityCollection](ksentitycollection.md) |  |
| o3d_document | 103 | Документ-модель | [ksDocument3D](ksdocument3d.md) | [IKompasDocument3D](ikompasdocument3d.md) |
| o3d_part | 104 | Деталь | [ksPart](kspart.md) | [IPart7](ipart7.md) |
| o3d_entity | 105 | Объект | [ksEntity](ksentity.md) | [IModelObject](imodelobject.md) |
| o3d_mateConstraint | 106 | сопряжение | [ksMateConstraint](ksmateconstraint.md) | [IMateConstraint3D](imateconstraint3d.md) |
| o3d_mateConstraintCollection | 107 | Массив сопряжений | [ksMateConstraintCollection](ksmateconstraintcollection.md) | [IMateConstraints3D](imateconstraints3d.md) |
| o3d_partCollection | 108 | Массив элементов сборки | [ksPartCollection](kspartcollection.md) | [IParts7](iparts7.md) |
| Объединенные типы объектов для создания EntityCollection |  |
| o3d_constrElement | 109 | конструктивные элементы-плоскости и оси (конструктивные от o3d_axis2Planes до o3d_plane3Points) |  |  |
| o3d_operationElement | 110 | Операции (от o3d_baseExtrusion до o3d_cylindricSpiral) |  |  |
| o3d_curveElement | 111 | Кривые (пространственные и ребра) |  |  |
| o3d_rasterFormat | 112 | интерфейс параметров для конвертации в растровый формат | [ksRasterFormatParam](ksrasterformatparam.md) |  |
| o3d_additionFormat | 113 | интерфейс параметров для конвертации в дополнительные форматы: jgs, sat, xt, x_b, step, stl, VRML | [ksAdditionFormatParam](ksadditionformatparam.md) |  |
| o3d_bodyCollection | 114 | интерфейс массива трехмерных тел | [ksBodyCollection](ksbodycollection.md) |  |
| o3d_body | 115 | интерфейс трехмерного тела | [ksBody](ksbody.md) | [IBody7](ibody7.md) |
| o3d_faceCollection | 116 | интерфейс массива граней | [ksFaceCollection](ksfacecollection.md) |  |
| o3d_tessellation | 117 | интерфейс триангуляции | [ksTessellation](kstessellation.md) | [ITesselllation7](itessellation7.md) |
| o3d_facet | 118 | интерфейс триангуляционной пластины | [ksFacet](ksfacet.md) |  |
| o3d_featureCollection | 119 | интерфейс массива объектов дерева | [ksFeatureCollection](ksfeaturecollection.md) |  |
| o3d_feature | 120 | интерфейс объекта дерева | [ksFeature](ksfeature.md) | [IFeature7](ifeature7.md) |
| o3d_edgeCollection | 121 | интерфейс массива ребер | [ksEdgeCollection](ksedgecollection.md) |  |
| o3d_orientedEdge | 122 | интерфейс ориентированного ребра | [ksOrientedEdge](ksorientededge.md) | [IOrientedEdge7](iorientededge7.md) |
| o3d_orientedEdgeCollection | 123 | интерфейс массива ориентированных ребер | [ksOrientedEdgeCollection](ksorientededgecollection.md) |  |
| o3d_loop | 124 | интерфейс цикла | [ksLoop](ksloop.md) | [ILoop7](iloop7.md) |
| o3d_loopCollection | 125 | интерфейс массива циклов | [ksLoopCollection](ksloopcollection.md) |  |
| o3d_curve3D | 126 | интерфейс математической кривой в трехмерном пространстве | [ksCurve3D](kscurve3d.md) | [IMathCurve3D](imathcurve3d.md) |
| o3d_surface | 127 | интерфейс математической поверхности в трехмерном пространстве | [ksSurface](kssurface.md) | [IMathSurface3D](imathsurface3d.md) |
| o3d_massInertiaParam | 128 | Интерфейс параметров для расчета массово-центровочных характеристик | [ksMassInertiaParam](ksmassinertiaparam.md) | [IMassInertiaParam7](imassinertiaparam7.md) |
| o3d_line3dParam | 129 | Интерфейс параметров 3dLine | [ksLineSeg3dParam](kslineseg3dparam.md) |  |
| o3d_circle3dParam | 130 | Интерфейс параметров 3dCircle | [ksCircle3dParam](kscircle3dparam.md) |  |
| o3d_ellipse3dParam | 131 | Интерфейс параметров 3dEllipce | [ksEllipse3dParam](ksellipse3dparam.md) |  |
| o3d_nurbsPoint3dParam | 132 | Интерфейс параметров точки для трехмерной NURBS | [ksNurbsPoint3dParam](ksnurbspoint3dparam.md) |  |
| o3d_nurbsPoint3dCollection | 133 | Интерфейс массива точек для трехмерной NURBS | [ksNurbsPoint3dCollection](ksnurbspoint3dcollection.md) |  |
| o3d_nurbsPoint3dCollCollection | 134 | Интерфейс массива массивов точек для трехмерной NURBS поверхности | [ksNurbsPoint3dCollCollection](ksnurbspoint3dcollcollection.md) |  |
| o3d_nurbsKnotCollection | 135 | Интерфейс массива узлов для трехмерного NURBS | [ksNurbsKnotCollection](ksnurbsknotcollection.md) |  |
| o3d_nurbs3dParam | 136 | Интерфейс параметров трехмерного NURBS | [ksNurbs3dParam](ksnurbs3dparam.md) |  |
| o3d_planeParam | 137 | Интерфейс параметров плоскости | [ksPlaneParam](ksplaneparam.md) |  |
| o3d_coneParam | 138 | Интерфейс параметров конической поверхности | [ksConeParam](ksconeparam.md) |  |
| o3d_cylinderParam | 139 | Интерфейс параметров цилиндрической поверхности | [ksCylinderParam](kscylinderparam.md) |  |
| o3d_sphereParam | 140 | Интерфейс параметров сферы | [ksSphereParam](kssphereparam.md) |  |
| o3d_torusParam | 141 | Интерфейс параметров тора | [ksTorusParam](kstorusparam.md) |  |
| o3d_nurbsSurfaceParam | 142 | Интерфейс параметров NURBS-поверхности | [ksNurbsSurfaceParam](ksnurbssurfaceparam.md) |  |
| o3d_mateConstraintGroup | 143 | Объект дерева: группа сопряжений | [IModelObject](imodelobject.md) | [IFeature7](ifeature7.md) |
| o3d_measurer | 144 | Интерфейс для измерений расстояния и угла между двумя примитивами (гранями, ребрами, вершинами) | [ksMeasurer](ksmeasurer.md) |  |
| o3d_selectionMng | 145 | Интерфейс менеджера выделенных объектов | [ksSelectionMng](ksselectionmng.md) | [ISelectionManager](iselectionmanager.md) |
| o3d_chooseMng | 146 | Интерфейс менеджера выбора (подсветки) объектов | [ksChooseMng](kschoosemng.md) | [IChooseManager](ichoosemanager.md) |
| o3d_arc3dParam | 147 | Интерфейс параметров трехмерной дуги | [ksArc3dParam](ksarc3dparam.md) |  |
| o3d_deletedCopyCollection | 148 | Интерфейс массива удаленных индексов для операций копирования и массивов компонент | [ksDeletedCopyCollection](ksdeletedcopycollection.md) |  |
| o3d_viewProjection | 149 | Интерфейс проекции отображения модели в окне | [ksViewProjection](ksviewprojection.md) |  |
| o3d_viewProjectionCollection | 150 | Интерфейс массива проекций отображения модели в окне | [ksViewProjectionCollection](ksviewprojectioncollection.md) |  |
| o3d_attribute | 151 | Интерфейс атрибута объекта модели | [ksAttribute3D](ksattribute3d.md) | [IAttribute](iattribute.md) |
| o3d_attributeCollection | 152 | Интерфейс массива атрибутов объекта модели | [ksAttribute3DCollection](ksattribute3dcollection.md) |  |
| o3d_componentPositioner | 153 | Интерфейс управления положением компонентов в сборке | [ksComponentPositioner](kscomponentpositioner.md) |  |
| o3d_modelLibrary | 154 | Интерфейс библиотеки моделей | [ksModelLibrary](ksmodellibrary.md) | [IInsertsLibrary](iinsertslibrary.md) |
| o3d_ObjectsFilter3D | 155 | Не используется |  |  |
| o3d_coordinate3dCollection | 156 | Интерфейс коллекции координат | [ksCoordinate3dCollection](kscoordinate3dcollection.md) |  |
| o3d_intersectionResult | 157 | Интерфейс результатов пересечений двух тел | [ksIntersectionResult](ksintersectionresult.md) |  |
| o3d_PolygonalLineVertexParam | 158 | Параметры вершины полилинии | [ksPolyLineVertexParam](kspolylinevertexparam.md) | [ICurveVertexParam](icurvevertexparam.md) |
| o3d_variableCollection | 159 | Массив параметрических переменных | [ksvariableCollection](ksvariablecollection.md) |  |
| o3d_sTrackingPointsMeasurer | 160 | Интерфейс для расчета координат точек при S- образном соединении прямолинейных рёбер | [IsTrackingPointsMeasurer](istrackingpointsmeasurer.md) |  |
| o3d_surfaceElement | 161 | Поверхности |  |  |
| o3d_designationElemen | 162 | Размеры и условные обозначения |  |  |
| o3d_copyleftObject | 163 | Объекты доступные для копирования |  |  |
| o3d_Embodiment | 164 | Исполнение |  | [IEmbodiment](iembodiment.md) |
| o3d_userMateConstraint | 165 | Пользовательское сопряжение |  | IMateConstraint + IUserObject3D |
| o3d_intervalVariable | 166 | Интервальная переменная |  |  |
| o3d_userFunc | 167 | Функциональная переменная |  |  |
| o3d_firstEntityElement2 | 500 | Первый из Entity2!!! |  |  |
| o3d_Equidistant3D | 501 | Эквидистанта 3D |  | [IEquidistant3D](iequidistant3d.md) |
| o3d_TrimmedCurve | 502 | Операция усечения кривой |  | [ITrimmedCurve](itrimmedcurve.md) |
| o3d_TrimmedCurveObject | 503 | Усеченная кривая |  | [ITrimmedCurve](itrimmedcurve.md) |
| o3d_AuxMeshCopy | 504 | Массив вспомогательной геометрии по сетке |  | [ILinearPattern](ilinearpattern.md) |
| o3d_AuxCircularCopy | 505 | Массив вспомогательной геометрии по концентрической сетке |  | [ICircularPattern](icircularpattern.md) |
| o3d_AuxCurveCopy | 506 | Массив вспомогательной геометрии вдоль кривой |  | [IPathPattern](ipathpattern.md) |
| o3d_PointDrivenPattern | 507 | Массив операций по точкам |  | [IPointDrivenPattern](ipointdrivenpattern.md) |
| o3d_PartsPointDrivenPattern | 508 | Массив компонентов по точкам |  | [IPointDrivenPattern](ipointdrivenpattern.md) |
| o3d_AuxMirrorOperation | 509 | Зеркальный массив вспомогательной геометрии |  | [IMirrorPattern](imirrorpattern.md) |
| o3d_ConnectCurve | 510 | Операция соединения кривых |  | [IConnectCurve](iconnectcurve.md) |
| o3d_ConnectCurveObject | 511 | Кривая соединения |  | [IModelObject](imodelobject.md) |
| o3d_FilletCurve | 512 | Операция скругления кривых |  | [IFilletCurve](ifilletcurve.md) |
| o3d_FilletCurveObject | 513 | Скругленная кривая |  | [IModelObject](imodelobject.md) |
| o3d_EquidistantSurface | 514 | Операция построения эквидистанты поверхности |  | [IEquidistantSurface](iequidistantsurface.md) |
| o3d_RuledSurface | 515 | Линейчатая поверхность |  | [IRuledSurface](iruledsurface.md) |
| o3d_TrimmedSurface | 516 | Операция усечения поверхности |  | [ITrimmedSurface](itrimmedsurface.md) |
| o3d_ExtensionSurface | 517 | Операция продления поверхности |  | [IExtensionSurface](iextensionsurface.md) |
| o3d_SurfaceThickening | 518 | Операция придания толщины поверхности |  | [ISurfaceThickening](isurfacethickening.md) |
| o3d_Arc3D | 519 | 3D дуга |  | [IArc3D](iarc3d.md) |
| o3d_AuxPointDrivenPattern | 520 | Массив вспомогательной геометрии по точкам |  | [IPointDrivenPattern](ipointdrivenpattern.md) |
| o3d_BodiesPointDrivenPattern | 521 | Массив тел по точкам |  | [IPointDrivenPattern](ipointdrivenpattern.md) |
| o3d_TablePattern | 522 | Массив операций по таблице из файла |  | [ITablePattern](itablepattern.md) |
| o3d_PartsTablePattern | 523 | Массив компонентов по таблице из файла |  | [ITablePattern](itablepattern.md) |
| o3d_AuxTablePattern | 524 | Массив вспомогательной геометрии по таблице из файла |  | [ITablePattern](itablepattern.md) |
| o3d_BodiesTablePattern | 525 | Массив тел по таблице из файла |  | [ITablePattern](itablepattern.md) |
| o3d_MeshPointsSurface | 526 | Поверхность по сети точек |  | [IMeshPointsSurface](imeshpointssurface.md) |
| o3d_CloudPointsSurface | 527 | Поверхность по пласту (облаку) точек |  | [ICloudPointsSurface](icloudpointssurface.md) |
| o3d_BodiesMeshCopy | 528 | Массив тел по сетке |  | [ILinearPattern](ilinearpattern.md) |
| o3d_BodiesCircularCopy | 529 | Массив тел по концентрической сетке |  | [ICircularPattern](icircularpattern.md) |
| o3d_BodiesCurveCopy | 530 | Массив тел вдоль кривой |  | [IPathPattern](ipathpattern.md) |
| o3d_Scaling3D | 531 | Масштабирование |  | [IScaling3D](iscaling3d.md) |
| o3d_MirrorPart | 532 | Зеркальная деталь, с внешней ссылкой на источник (зеркальная вставка детали заготовки) |  | [IBilletObsolete](ibilletobsolete.md) |
| o3d_sheetMetalUndercut | 533 | Листовой металл, операция подсечка |  | [ISheetMetalUndercut](isheetmetalundercut.md) |
| o3d_sheetMetalPlate | 534 | Листовой металл, операция пластина |  | [ISheetMetalPlate](isheetmetalplate.md) |
| o3d_sheetMetalCombinedBend | 535 | Листовой металл, операция комбинированный сгиб, - cгиб по эскизу |  | [ISheetMetalSketchBend](isheetmetalsketchbend.md) |
| o3d_sheetMetalBendStraighten | 536 | Листовой металл, операция разогнуть |  | [ISheetMetalBendedStraighten](isheetmetalbendedstraighten.md) |
| o3d_sheetMetalBendBended | 537 | Листовой металл, операция согнуть |  | [ISheetMetalBendedStraighten](isheetmetalbendedstraighten.md) |
| o3d_sheetMetalBendUnfold | 538 | Листовой металл, операция развертка |  | [ISheetMetalBendUnfoldParameters](isheetmetalbendunfoldparameters.md) |
| o3d_sheetMetalClosedCorner | 539 | Листовой металл, операция 'замыкание углов' |  | [ISheetMetalClosedCorner](isheetmetalclosedcorner.md) |
| o3d_sheetMetalBendObject | 540 | Листовой металл, сгибы листовых операций |  | [IModelObject](imodelobject.md) |
| o3d_sheetMetalDimpleCutout | 541 | Листовой металл, закрытая штамповка |  | [ISheetMetalPressForming](isheetmetalpressforming.md) |
| o3d_sheetMetalDrawnCutout | 542 | Листовой металл, открытая штамповка |  | [ISheetMetalPressForming](isheetmetalpressforming.md) |
| o3d_sheetMetalBeat | 543 | Листовой металл, буртик |  | [ISheetMetalShoulder](isheetmetalshoulder.md) |
| o3d_sheetMetalLouver | 544 | Листовой металл, жалюзи |  | [ISheetMetalJalousie](isheetmetaljalousie.md) |
| o3d_sheetMetalCowling | 545 | Обечайка |  | [ISheetMetalRuledShell](isheetmetalruledshell.md) |
| o3d_PointsArrOnCurve | 546 | Группа точек по кривой |  | [IPointsArrOnCurve](ipointsarroncurve.md) |
| o3d_PointsArrFromFile | 547 | Группа точек из файла |  | [IPointsArrFromFile](ipointsarrfromfile.md) |
| o3d_PointsArrOnSurface | 548 | Группа точек на поверхности |  | [IPointsArrOnSurface](ipointsarronsurface.md) |
| o3d_ArrayExemplar | 549 | Экземпляр массива |  | [IModelObject](imodelobject.md) |
| o3d_AuxGeomArrayExemplar | 550 | Экземпляр массива вспомогательной геометрии |  | [IModelObject](imodelobject.md) |
| o3d_BodyArrayExemplar | 551 | Экземпляр массива копирования тел |  | [IModelObject](imodelobject.md) |
| o3d_NurbsSurfaceByCurvesMesh | 552 | Сплайновая поверхность по сетке кривых |  | [INurbsSurfacesByCurvesMeshs](inurbssurfacesbycurvesmeshs.md) |
| o3d_PlaneByPointAndTangentToFace | 553 | Конструктивная касательная плоскость к грани в точке |  | [IPlane3DTangentToFaceInPoint](iplane3dtangenttofaceinpoint.md) |
| o3d_PlaneByPlaneCurve | 554 | Конструктивная касательная плоскость через плоскую кривую |  | [IPlane3DByPlaneCurve](iplane3dbyplanecurve.md) |
| o3d_JointSurface | 555 | Поверхность соединения |  | [IJointSurface](ijointsurface.md) |
| o3d_DistanceAngleMeasure | 556 | Объект 'Измерение расстояния и угла' |  | [IDistanceAngleMeasurement3D](idistanceanglemeasurement3d.md) |
| o3d_EdgeLengthMeasure | 557 | Объект 'Измерение длины ребра' |  | [IEdgeLengthMeasurement3D](iedgelengthmeasurement3d.md) |
| o3d_AreaMeasure | 558 | Объект 'Измерение площади' |  | [IAreaMeasurement3D](iareameasurement3d.md) |
| o3d_AxisFromPointByDirection | 559 | Ось через вершину по направлению |  | [IAxis3DByPointAndObject](iaxis3dbypointandobject.md) |
| o3d_Curve3DWithoutHistory | 560 | Кривая без истории |  | [IUnhistoredCurve3D](iunhistoredcurve3d.md) |
| o3d_CurveBy2Projections | 561 | Кривая по двум проекциям |  | [ICurveBy2Projections](icurveby2projections.md) |
| o3d_CurveByLaw | 562 | Кривая по закону |  | [ICurveByLaw](icurvebylaw.md) |
| o3d_IsoparametricCurve | 563 | Изопараметрическая кривая |  | [IIsoparametricCurve](iisoparametriccurve.md) |
| o3d_CurveOutLine | 564 | Линия очерка |  | [ICurveOutLine](icurveoutline.md) |
| o3d_SplineOnSurface | 565 | Сплайн на поверхности |  | [ISplineOnSurface](isplineonsurface.md) |
| o3d_IsoparametricCurvesSet | 566 | Группа изопараметрических кривых |  | [IIsoparametricCurvesSet](iisoparametriccurvesset.md) |
| o3d_ProjectionCurve | 567 | Проекционная кривая |  | [IProjectionCurve](iprojectioncurve.md) |
| o3d_Contour3D | 568 | Контур 3D |  | [IContour3D](icontour3d.md) |
| o3d_BodyReposition | 569 | Перепозиционирование тела, поверхности |  | [IBodyReposition](ibodyreposition.md) |
| o3d_LineSegment3D | 570 | Отрезок 3D |  | [ILineSegment3D](ilinesegment3d.md) |
| o3d_Billet | 571 | Операция 'деталь заготовка' |  | [IBilletObsolete](ibilletobsolete.md) |
| o3d_PolyLine3DPoint | 572 | Точка ломаной и сплайна |  | [IModelObject](imodelobject.md) |
| o3d_OperationLinearDimension | 573 | Управляющий линейный размер операции 3D |  | [IBaseLineDimension3D](ibaselinedimension3d.md) |
| o3d_OperationAngularDimension | 574 | Управляющий угловой размер операции 3D |  | [IAngleDimension3D](iangledimension3d.md) |
| o3d_OperationRadialDimension | 575 | Управляющий радиальный размер операции 3D |  | [IRadialDimension3D](iradialdimension3d.md) |
| o3d_OperationDiametralDimension | 576 | Управляющий диаметральный размер операции 3D |  | [IDiametralDimension3D](idiametraldimension3d.md) |
| o3d_SketchLinearDimension | 577 | Управляющий линейный размер эскиза 3D |  | [IBaseLineDimension3D](ibaselinedimension3d.md) |
| o3d_SketchAngularDimension | 578 | Управляющий угловой размер эскиза 3D |  | [IAngleDimension3D](iangledimension3d.md) |
| o3d_SketchBreakAngularDimension | 579 | Управляющий угловой размер эскиза 3D с обрывом |  | [IAngleDimension3D](iangledimension3d.md) |
| o3d_SketchRadialDimension | 580 | Управляющий радиальный размер эскиза 3D |  | [IRadialDimension3D](iradialdimension3d.md) |
| o3d_SketchBreakRadialDimension | 581 | Управляющий радиальный размер эскиза 3D с обрывом |  | [IRadialDimension3D](iradialdimension3d.md) |
| o3d_SketchDiametralDimension | 582 | Управляющий диаметральный размер эскиза 3D |  | [IDiametralDimension3D](idiametraldimension3d.md) |
| o3d_Hole3D | 583 | Отверстие 3D |  | [IHole3D](ihole3d.md) |
| o3d_UserObjectOperation | 584 | Пользовательская многотельная операция |  | [IUserObject3D](iuserobject3d.md) |
| o3d_Zone3D | 585 | Зона 3D |  | [IZone](izone.md) |
| o3d_Zone3DDivision | 586 | Разбиение зон |  | [IZoneDivision](izonedivision.md) |
| o3d_Zones3D | 587 | Группа Зоны 3D |  | [IZonesManager](izonesmanager.md) |
| o3d_WireFrame3D | 588 | Трехмерный каркас |  |  |
| o3d_CopyGeometry | 589 | Копия геометрии |  | [ICopyGeometry](icopygeometry.md) |
| o3d_CollectionGeometry | 590 | Коллекция геометрии |  | [ICollectionGeometry](icollectiongeometry.md) |
| o3d_MeshPatternAnyCopy | 591 | Копирование произвольных объектов по сетке |  | [ILinearPattern](ilinearpattern.md) |
| o3d_CircularPatternAnyCopy | 592 | Копирование произвольных объектов по окружности |  | [ICircularPattern](icircularpattern.md) |
| o3d_CurvePatternAnyCopy | 593 | Копирование произвольных объектов по кривой |  | [IPathPattern](ipathpattern.md) |
| o3d_PointDrivenPatternAnyCopy | 595 | Копирование произвольных объектов по точкам |  | [IPointDrivenPattern](ipointdrivenpattern.md) |
| o3d_TablePatternAnyCopy | 596 | Копирование произвольных объектов по таблице |  | [ITablePattern](itablepattern.md) |
| o3d_LinearUnhistoriedDimension | 597 | Импортированный линейный размер |  | [IBaseLineDimension3D](ibaselinedimension3d.md) |
| o3d_AngularUnhistoriedDimension | 598 | Импортированный угловой размер |  | [IAngleDimension3D](iangledimension3d.md) |
| o3d_RadialUnhistoriedDimension | 599 | Импортированный радиальный размер |  | [IRadialDimension3D](iradialdimension3d.md) |
| o3d_DiametralUnhistoriedDimension | 600 | Импортированный диаметральный размер |  | [IDiametralDimension3D](idiametraldimension3d.md) |
| o3d_FaceLift | 601 | Операция подтягивания граней |  | [IModelObject](imodelobject.md) |
| o3d_UserWireFrame3D | 602 | Трехмерный каркас - пользовательский объект |  | [IUserObject3D](iuserobject3d.md) |
| o3d_UndefPartObject | 603 | Модельный объект неопределенного типа |  | [IModelObject](imodelobject.md) |
| o3d_SpecRough3D | 604 | Неуказанная шероховатость 3D |  | [ISpecRough3D](ispecrough3d.md) |
| o3d_SketchBreakLinearDimension | 605 | Управляющий линейный размер эскиза 3D с обрывом |  | [IBaseLineDimension3D](ibaselinedimension3d.md) |
| o3d_sheetMetalRuledCowling | 606 | Линейчатая обечайка |  | [ISheetMetalLinearRuledShell](isheetmetallinearruledshell.md), [ISheetMetalRuledShell](isheetmetalruledshell.md) |
| o3d_UserDesignationObject3D | 607 | Пользовательский объект обозначение 3D |  | [IUserObject3D](iuserobject3d.md) |
| o3d_SplineFormOperation | 608 | Операция прямого редактирования |  |  |
| o3d_UnhistoriedBase3D | 609 | База без истории |  | [IBase3D](ibase3d.md) |
| o3d_UnhistoriedThread | 610 | Резьба без истории |  | [IModelObject](imodelobject.md) |
| o3d_UserDesignationCompObj | 611 | Составной объект для пользовательских объектов обозначений 3D |  | [IUserObject3D](iuserobject3d.md) |
| o3d_UserFolder | 612 | Пользовательская директория 3D |  | [IUserObject3D](iuserobject3d.md) |
| o3d_MeshObject3D | 613 | Полигональный объект 3D |  | [IMeshObject3D](imeshobject3d.md) |
| o3d_sheetMetalRib | 614 | Ребро усиления |  | [ISheetMetalRib](isheetmetalrib.md) |
| o3d_axis3D | 615 | Ось 3D |  | [IAxis3D](iaxis3d.md) |
| o3d_SubFoldLine | 616 | Подобъект Линия сгиба |  | [IModelObject](imodelobject.md) |
| o3d_OperationLeaderDimension | 617 | Управляющий размер операции в виде линии выноски |  | [IBaseLeader3D](ibaseleader3d.md) |
| o3d_FullFillet | 618 | Полное скругление |  | [IFullFillet](ifullfillet.md) |
| o3d_DynamicCrossSection | 619 | Динамическое сечение |  | [IDynamicCrossSection](idynamiccrosssection.md) |
| o3d_RestoredSurface | 620 | Восстановленная поверхность |  | [IRestoredSurface](irestoredsurface.md) |
| o3d_CurvatureGraph | 621 | График кривизны |  |  |
| o3d_CollisionObject | 622 | Информация о коллизии |  |  |
| o3d_CurvatureCheckObject | 623 | Проверка кривизны |  |  |
| o3d_ContinuityCheck | 624 | Проверка непрерывности |  |  |
| o3d_SketchFace | 625 | Контур эскиза |  |  |
| o3d_SectionAnalysis | 626 | Сетка графиков кривизны |  |  |
| o3d_Text3D | 627 | Надпись 3D |  |  |
| o3d_SketchArcDimension | 628 | Управляющий размер дуги окружности эскиза 3D |  |  |
| o3d_ArcDimension3D | 629 | Размер дуги окружности 3D |  |  |
| o3d_sheetMetalPunch | 630 | Листовой металл, штамповка телом |  |  |
| o3d_sheetMetalFlanging | 631 | Листовой металл, отбортовка |  |  |
| o3d_FaceMover | 632 | Операция переместить грани |  |  |
| o3d_SplitSolid | 633 | Операция Разрезать |  |  |
| o3d_sheetMetalConvertFromBody | 634 | Операция Преобразования в листовое тело |  |  |
| o3d_ConicSectionSurface | 635 | Поверхность конического сечения |  |  |
| o3d_TechnicalDemand3D | 636 | Технические требования 3D |  | [ITechnicalDemand3D](itechnicaldemand3d.md) |
| o3d_ModelText | 637 | Текст в модели |  | [IModelText](imodeltext.md) |
| o3d_ModelTable | 638 | Таблица в модели |  | [IModelTable](imodeltable.md) |
| o3d_ConicCurve3D | 639 | Коническая 3D кривая |  |  |
| o3d_ExtensionCurve | 640 | Продление кривой |  |  |
| o3d_WrapCurve | 641 | Свернутая кривая |  |  |
| o3d_UnwrapCurve | 642 | Развернутая кривая. |  |  |
| o3d_PlaneUnhistoried | 643 | Плоскость без истории |  |  |
| o3d_DraftFromEdges | 644 | Операция "Уклон от базовой линии" |  |  |
| o3d_lastEntityElement2 | 1500 | Всегда последний из Entity2!!! |  |  |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |