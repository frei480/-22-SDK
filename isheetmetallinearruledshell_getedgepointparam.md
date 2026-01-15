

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLinearRuledShell ](isheetmetallinearruledshell.md) > [ISheetMetalLinearRuledShell - методы ](isheetmetallinearruledshell_methods.md) GetEdgePointParam - Получение параметров точки ребра | Scroll [ [ [ ](isheetmetallinearruledshell_getedgepointparams.md "К следующему разделу")](isheetmetallinearruledshell_methods.md "На уровень выше")](isheetmetallinearruledshell_deleteedge.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinearruledshell.md)

Синтаксис Automation:

BOOL GetEdgePointParam( long EdgeIndex, BOOL StartPoint, double * X, double * Y, double * Z, double * T, IModelObject * * AssociateVertex );

Синтаксис COM:

HRESULT GetEdgePointParam( long EdgeIndex, BOOL StartPoint, double * X, double * Y, double * Z, double * T, IModelObject * * AssociateVertex, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| EdgeIndex | \- индекс ребра. |
| --- | --- |
| StartPoint | \- TRUE - начальная точка, \- FALSE - конечная точка. |
  
Выходные параметры:

| X, Y, Z | \- координаты. |
| --- | --- |
| T | \- параметр кривой. |
| AssociateVertex | \- ассоциативный объект |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |