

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) Интерфейс IControlPoint | Scroll [ [ [ ](icontrolpoint_points.md "К следующему разделу")](bc2284488.md "На уровень выше")](iconjunctivepoint_setdirectionobject2.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс контрольной точки.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IPoint3D](ipoint3d.md)

[IControlPoint](icontrolpoint.md)

[ILocalCSObject](ilocalcsobject.md)

Примечание:

1\. Интерфейс можно получить, используя свойство [IControlPoints::ControlPoint](icontrolpoints_controlpoint.md) или [IModelObjects::Item](imodelobjects_item.md) или метод [IControlPoints::Add](icontrolpoints_add.md).

2\. Интерфейс наследует у интерфейса [IPoint3D](ipoint3d.md) пространственной точки все методы и свойства для позиционирования, за исключением следующих:

[Symbol](ipoint3d_symbol.md)() - невозможно установить значения свойства, поскольку стиль отображения точки постоянный; получаемое значение свойства во всех случаях будет одинаковым, равным ksCirclePoint из перечисления [ksAnnotationSymbolEnum](ksannotationsymbolenum.md).

3\. С помощью метода [IUnknown::QueryInterface](recomendation.md) у интерфейса можно получить интерфейс подчиненного объекта ЛСК [ILocalCSObject](ilocalcsobject.md).

Подразделы:

[IControlPoint - свойства ](icontrolpoint_points.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |