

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - свойства ](ilocalcoordinatesystem_props.md) DefaultObject - Получить примитив ЛСК (ось или плоскость) | Scroll [ [ [ ](ilocalcoordinatesystem_hidden.md "К следующему разделу")](ilocalcoordinatesystem_props.md "На уровень выше")](ilocalcoordinatesystem_current.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Тип данных: указатель на интерфейс объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| DefaultObject = iObject.DefaultObject( type ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| DefaultObject = iObject.GetDefaultObject( type ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DefaultObject( type, &DefaultObject ); | Получить свойство |
| --- | --- |
  
Входные параметры:

| type | \- тип объекта из перечисления [ksObj3dTypeEnum](obj3dtype.md); допустимые типы: \- o3d_axisOX, \- o3d_axisOY \- o3d_axisOZ, \- o3d_planeXOY, \- o3d_planeXOZ, \- o3d_planeYOZ. |
| --- | --- |
  
Возвращаемое значение:

| Указатель на примитив ЛСК (ось или плоскость). | \- в случае успеха; |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Позволяет получить указатель на примитив ЛСК (ось или плоскость) в виде указателя на интерфейс [IModelObject](imodelobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |