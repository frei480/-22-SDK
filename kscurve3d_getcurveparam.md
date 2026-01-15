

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [ICurve3D - методы ](kscurve3d_methods.md) GetCurveParam - Получить параметры линии, окружности, эллипса, NURBS или NULL | Scroll [ [ [ ](kscurve3d_getderivativet.md "К следующему разделу")](kscurve3d_methods.md "На уровень выше")](kscurve3d_calculatepolygon.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurve3d.md)

Синтаксис Automation:

LPDISPATCH GetCurveParam();

Синтаксис COM:

LPUNKNOWN GetCurveParam();

Возвращаемое значение:

|  | \- указатель на интерфейс параметра кривой. |
| --- | --- |
  
Примечание:

В соответствии с типом объекта метод вернет указатель на интерфейс параметра:

| \- отрезка | [ksILineSeg3dParam](kslineseg3dparam.md) или [ILineSeg3dParam,](kslineseg3dparam.md) |
| --- | --- |
| \- дуги окружности | [ksArc3dParam](ksarc3dparam.md) или [IArc3dParam,](ksarc3dparam.md) |
| \- окружности | [ks ICircle3dParam ](kscircle3dparam.md)или [ICircle3dParam,](kscircle3dparam.md) |
| \- эллипса | [ksEllipse3dParam](ksellipse3dparam.md) или [IEllipse3dParam,](ksellipse3dparam.md) |
| \- NURBS | [kIsNurbs3dParam](ksnurbs3dparam.md) или [INurbs3dParam.](ksnurbs3dparam.md) |
  
Зная тип объекта, можно базовый интерфейс привести к конечному (IDispatch или IUnknown). Для определения типа объекта можно воспользоваться методами [IsLineSeg](kscurve3d_islineseg.md), [IsArc](kscurve3d_isarc.md), [IsCircle](kscurve3d_iscircle.md), [IsEllipse](kscurve3d_isellipse.md), [IsNurbs](kscurve3d_isnurbs.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |