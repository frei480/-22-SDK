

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - методы ](ilocalcoordinatesystem_methods.md) SetDisplacementByAxis - Установить смещение по оси | Scroll [ [ [ ](ilocalcoordinatesystem_setstartingorientation.md "К следующему разделу")](ilocalcoordinatesystem_methods.md "На уровень выше")](ilocalcoordinatesystem_setassociationobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Синтаксис Automation:

BOOL SetDisplacementByAxis( ksObj3dTypeEnum axis,

double NewVal );

Синтаксис COM:

HRESULT SetDisplacementByAxis( ksObj3dTypeEnum axis,

double NewVal

BOOL * Result);

Входные параметры:

| axis | \- тип оси из перечисления [ksObj3dTypeEnum](obj3dtype.md) допустимые типы: \- o3d_axisOX, \- o3d_axisOY \- o3d_axisOZ. |
| --- | --- |
| NewVal | \- величина смещения. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха; |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Позволяет установить смещение точки начала координат ЛСК вдоль оси ЛСК.

2\. Чтобы изменения вступили в силу, нужно вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |