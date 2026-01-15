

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс ICurveVertexParam ](icurvevertexparam.md) > [ICurveVertexParam - свойства ](icurvevertexparam_props.md) BuildingType - Способ построения сегмента кривой | Scroll [ [ [ ](icurvevertexparam_index.md "К следующему разделу")](icurvevertexparam_props.md "На уровень выше")](icurvevertexparam_buildingobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurvevertexparam.md)

Тип данных: из перечисления [ksLineBuildingType](kslinebuildingtype.md)

Синтаксис Automation:

| BuildingType = iObject.BuildingType; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.BuildingType = BuildingType; | Установить свойство ([* ](1.md)) |
| BuildingType = iObject.GetBuildingType(); | Получить свойство ([**](2.md)) |
| iObject.SetBuildingType(BuildingType); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BuildingType (&BuildingType) | Получить свойство |
| --- | --- |
| iObject->put_BuildingType (BuildingType) | Установить свойство |
  
Примечание:

1\. Для сплайна используются только константы ksLBTByPoint и ksLBTByPoint3DParams.

2\. В случае задания ksLBTByPoint3DParams начинают работать свойства PointType и PointParameters.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |