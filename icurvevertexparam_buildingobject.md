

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс ICurveVertexParam ](icurvevertexparam.md) > [ICurveVertexParam - свойства ](icurvevertexparam_props.md) BuildingObject - Объект, относительно которого ведется построение | Scroll [ [ [ ](icurvevertexparam_buildingtype.md "К следующему разделу")](icurvevertexparam_props.md "На уровень выше")](icurvevertexparam_associationvertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurvevertexparam.md)

Тип данных: Указатель на интерфейс модельного объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| BuildingObject = iObject.BuildingObject; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.BuildingObject = BuildingObject; | Установить свойство ([* ](1.md)) |
| BuildingObject = iObject.GetBuildingObject(); | Получить свойство ([**](2.md)) |
| iObject.SetBuildingObject(BuildingObject); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BuildingObject (&BuildingObject) | Получить свойство |
| --- | --- |
| iObject->put_BuildingObject (BuildingObject) | Установить свойство |
  
Примечание:

Задать объект, относительно которого ведется построение, можно для типа построения ksLineBuildingType, равного ksLBTParallel и ksLBTPerpendicular.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |