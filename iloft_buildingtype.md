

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс ILoft ](iloft.md) > [ILoft - свойства ](iloft_propers.md) BuildingType - Способы построения элемента у крайних сечений | Scroll [ [ [ ](iloft_closed.md "К следующему разделу")](iloft_propers.md "На уровень выше")](iloft_buildingobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloft.md)

Тип данных: Значение из перечисления [ksLoftBuildingType](ksloftbuildingtype.md).

Синтаксис Automation:

| BuildingType = Object.BuildingType( BeginSection ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BuildingType( BeginSection ) = BuildingType | Установить свойство ([* ](1.md)) |
| BuildingType = Object.GetBuildingType( BeginSection ) | Получить свойство ([**](2.md)) |
| Object.SetBuildingType( BeginSection, BuildingType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BuildingType( BeginSection, &BuildingType ) | Получить свойство |
| --- | --- |
| Object.put_BuildingType( BeginSection, BuildingType ) | Установить свойство |
  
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