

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IPointsArrOnCurve ](ipointsarroncurve.md) > [IPointsArrOnCurve - свойства ](ipointsarroncurve_props.md) OffsetType - Получить способ задания границ | Scroll [ [ [ ](ipointsarroncurve_onoffsets.md "К следующему разделу")](ipointsarroncurve_props.md "На уровень выше")](ipointsarroncurve_offsetdirection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipointsarroncurve.md)

Тип данных: из перечисления [ksPoint3DCurveParamTypeEnum](kspoint3dcurveparamtypeenum.md)

Синтаксис Automation:

| OffsetType = Object.OffsetType( FirstPoint ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.OffsetType( FirstPoint ) = OffsetType | Установить свойство ([* ](1.md)) |
| OffsetType = Object.GetOffsetType( FirstPoint ) | Получить свойство ([**](2.md)) |
| Object.SetOffsetType( FirstPoint, OffsetType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_OffsetType( FirstPoint, &OffsetType ) | Получить свойство |
| --- | --- |
| Object.put_OffsetType( FirstPoint, OffsetType ) | Установить свойство |
  
Входные параметры:

| BOOL FirstPoint | \- для первой точки. |
| --- | --- |
  
Примечание:

Свойство позволяет устанавливать и получать способ задания границ.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |