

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePattern ](ifeaturepattern.md) > [IFeaturePattern - методы ](ifeaturepattern_methods.md) > [Интерфейс IPointDrivenPattern ](ipointdrivenpattern.md) > [IPointDrivenPattern - свойства ](ipointdrivenpattern_props.md) ProjectionPoints - Признак проецирования управляющих точек эскиза | Scroll [ [ [ ](ipointdrivenpattern_saveinitialorientation.md "К следующему разделу")](ipointdrivenpattern_props.md "На уровень выше")](ipointdrivenpattern_orientationtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipointdrivenpattern.md)

Тип данных: BOOL

Синтаксис Automation:

| ProjectionPoints = Object.ProjectionPoints | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ProjectionPoints = ProjectionPoints | Установить свойство ([* ](1.md)) |
| ProjectionPoints = Object.GetProjectionPoints() | Получить свойство ([**](2.md)) |
| Object.SetProjectionPoints( ProjectionPoints ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ProjectionPoints( &ProjectionPoints ) | Получить признак проецирования |
| --- | --- |
| Object.put_ProjectionPoints( ProjectionPoints ) | Установить признак проецирования |
  
Значения свойства:

| TRUE | \- проецировать точки, |
| --- | --- |
| FALSE | \- не проецировать точки. |
  
Позволяет получать признак проецирования управляющих точек эскиза на плоскость, параллельную плоскости эскиза и проходящую через базовую точку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |