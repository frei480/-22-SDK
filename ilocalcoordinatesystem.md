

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) Интерфейс ILocalCoordinateSystem | Scroll [ [ [ ](ilocalcoordinatesystem_props.md "К следующему разделу")](bc2284488.md "На уровень выше")](icontrolpoint_showname.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс локальной системы координат.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IPoint3D](ipoint3d.md)

[ILocalCoordinateSystem](ilocalcoordinatesystem.md)

[ILocalCSObject](ilocalcsobject.md)

Примечание:

1\. Интерфейс можно получить, используя свойство интерфейса коллекции ЛСК [ILocalCoordinateSystems::LocalCoordinateSystem](ilocalcoordinatesystems_localcoordinatesystem.md) или метод [ILocalCoordinateSystems::Add](ilocalcoordinatesystems_add.md).

2\. Интерфейс наследует от интерфейса 3D точки [IPoint3D](ipoint3d.md) все методы и свойства для позиционирования ЛСК.

3\. Интерфейс позволяет задавать смещение вдоль собственных осей ЛСК с помощью метода [ILocalCoordinateSystem::SetDisplacementByAxis](ilocalcoordinatesystem_setdisplacementbyaxis.md).

4\. С помощью метода [IUnknown::QueryInterface](recomendation.md) у интерфейса можно получить интерфейс подчиненного объекта ЛСК [ILocalCSObject](ilocalcsobject.md).

Подразделы:

[ILocalCoordinateSystem - свойства ](ilocalcoordinatesystem_props.md)

[ILocalCoordinateSystem - методы ](ilocalcoordinatesystem_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |