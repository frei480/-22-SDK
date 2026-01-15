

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс ILoft ](iloft.md) > [ILoft - свойства ](iloft_propers.md) BuildingObject - Направляющий объект построения элемента у крайних сечений | Scroll [ [ [ ](iloft_buildingtype.md "К следующему разделу")](iloft_propers.md "На уровень выше")](iloft_axisline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloft.md)

Тип данных: Указатель на интерфейс [IModelObject](imodelobject.md).

Синтаксис Automation:

| BuildingObject = Object.BuildingObject( BeginSection ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BuildingObject( BeginSection ) = BuildingObject | Установить свойство ([* ](1.md)) |
| BuildingObject = Object.GetBuildingObject( BeginSection ) | Получить свойство ([**](2.md)) |
| Object.SetBuildingObject( BeginSection, BuildingObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BuildingObject( BeginSection, &BuildingObject ) | Получить свойство |
| --- | --- |
| Object.put_BuildingObject( BeginSection, BuildingObject ) | Установить свойство |
  
Входные параметры:

| BOOL BeginSection | \- TRUE у начального сечения, \- FALSE - у конечного сечения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |