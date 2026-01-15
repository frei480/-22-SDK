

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Динамическое сечение ](cu1734180.md) > [Интерфейс IDynamicCrossSectionStepParametersByBorderPoints ](idynamiccrosssectionstepparametersbyborderpoints.md) > [IDynamicCrossSectionStepParametersByBorderPoints - методы ](idynamiccrosssectionstepparametersbyborderpoints_methods.md) GetPoint - Получить координату точки | Scroll [ [ [ ](idynamiccrosssectionstepparametersbyborderpoints_setpoint.md "К следующему разделу")](idynamiccrosssectionstepparametersbyborderpoints_methods.md "На уровень выше")](idynamiccrosssectionstepparametersbyborderpoints_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idynamiccrosssectionstepparametersbyborderpoints.md)

Синтаксис Automation:

BOOL GetPoint( BOOL First, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetPoint( BOOL First, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| First | \- TRUE - первая вершина, FALSE - вторая вершина. |
| --- | --- |
  
Выходные параметры:

| X,Y, Z | \- координаты вершины. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |