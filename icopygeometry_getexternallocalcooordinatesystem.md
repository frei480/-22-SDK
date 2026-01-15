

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ICopyGeometry ](icopygeometry.md) > [ICopyGeometry - методы ](icopygeometry_methods.md) GetExternalLocalCooordinateSystem - Система координат из внешнего документа | Scroll [ [ [ ](icopygeometry_isinitialobject.md "К следующему разделу")](icopygeometry_methods.md "На уровень выше")](icopygeometry_destroy.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icopygeometry.md)

Синтаксис Automation:

LPDISPATCH GetExternalLocalCooordinateSystem( IKompasDocument3D * ExternalDocument3D );

Синтаксис COM:

HRESULT GetExternalLocalCooordinateSystem( IKompasDocument3D * ExternalDocument3D, ILocalCoordinateSystem * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ILocalCoordinateSystem](ilocalcoordinatesystem.md). |
| --- | --- |
  
Входные параметры:

| ExternalDocument3D | \- указатель на интерфейс 3D документа, из которого выполнялось копирование, [IKompasDocument3D](ikompasdocument3d.md). |
| --- | --- |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |