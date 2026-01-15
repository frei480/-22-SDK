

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Пересчет модели с учетом допусков ](bc2277893.md) > [Интерфейс IToleranceRecalcsManager ](itolerancerecalcsmanager.md) > [IToleranceRecalcsManager- методы ](itolerancerecalcsmanager_methods.md) AddRecalcCopy - Создать пересчет размеров по образцу | Scroll [ [ [ ](itolerancerecalcsmanager_getrecalc.md "К следующему разделу")](itolerancerecalcsmanager_methods.md "На уровень выше")](itolerancerecalcsmanager_addrecalc.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itolerancerecalcsmanager.md)

Синтаксис Automation:

LPDISPATCH AddRecalcCopy( IToleranceRecalc * Source );

Синтаксис СОМ:

HRESULT AddRecalcCopy( IToleranceRecalc * Source, IToleranceRecalc ** Result );

Возвращаемое значение:

|  | \- указатель на интерфейс пересчета размеров [IToleranceRecalc](itolerancerecalc.md). |
| --- | --- |
  
Входные параметры

| Source | \- указатель на копируемый пересчет размеров [IToleranceRecalc](itolerancerecalc.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |