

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Группы ](bb2344629.md) > [Интерфейс IDrawingGroup ](idrawinggroup.md) > [IDrawingGroup - методы ](idrawinggroup_methods.md) AddRegion - Добавить объекты в группу рамкой | Scroll [ [ [ ](idrawinggroup_clear.md "К следующему разделу")](idrawinggroup_methods.md "На уровень выше")](idrawinggroup_addobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawinggroup.md)

Синтаксис Automation:

BOOL AddRegion( long RegionType,

double XMin,

double YMin,

double XMax,

double YMax );

Синтаксис COM:

HRESULT AddRegion( ksRegionTypeEnum RegionType,

double XMin,

double YMin,

double XMax,

double YMax,

BOOL * Result );

Входные параметры:

| RegionType | \- тип рамки из перечисления [ksRegionTypeEnum](ksregiontypeenum.md), |
| --- | --- |
| XMin, YMin | \- координаты нижнего левого угла рамки, |
| XMax, YMax | \- координаты верхнего правого угла рамки. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет добавить объекты в группу рамкой.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |