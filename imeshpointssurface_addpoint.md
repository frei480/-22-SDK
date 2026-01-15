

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurface ](imeshpointssurface.md) > [IMeshPointsSurface - методы ](bc2291576.md) AddPoint - Добавить точку в создаваемый ряд точек | Scroll [ [ [ ](imeshpointssurface_addpointsseries.md "К следующему разделу")](bc2291576.md "На уровень выше")](bc2291576.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](imeshpointssurface.md)

Синтаксис Automation:

LPDISPATCH AddPoint( double X,

double Y,

double Z,

double Weight,

ksPoint3DTypeEnum PointType,

IModelObject * AssociationObject );

Синтаксис COM:

HRESULT AddPoint( double X,

double Y,

double Z,

double Weight,

ksPoint3DTypeEnum PointType,

IModelObject * AssociationObject,

IKompasAPIObject ** Result );

Возвращаемое значение:

Указатель на интерфейс параметров точки

Входные параметры:

| X, Y, Z | \- координаты точки, |
| --- | --- |
| Weight | \- вес точки, |
| PointType | \- тип параметров точки, |
| AssociationObject | \- опорный объект. |
  
Примечание:

Метод должен вызываться между вызовами методов [IMeshPointsSurface::BeginPointsSeries](imeshpointssurface_beginpointsseries.md) и [IMeshPointsSurface::EndPointsSeries](imeshpointssurface_endpointsseries.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |