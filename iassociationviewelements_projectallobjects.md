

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IAssociationViewElements ](iassociationviewelements.md) > [IAssociationViewElements - свойства ](iassociationviewelements_props.md) ProjectAllObjects - Передавать в вид все объекты | Scroll [ [ [ ](iassociationviewelements_projectaxis.md "К следующему разделу")](iassociationviewelements_props.md "На уровень выше")](iassociationviewelements_projectalldesignations.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationviewelements.md)

Тип данных: BOOL

Синтаксис Automation:

| ProjectAllObjects = Object.ProjectAllObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ProjectAllObjects = ProjectAllObjects | Установить свойство ([* ](1.md)) |
| ProjectAllObjects = Object.GetProjectAllObjects() | Получить свойство ([**](2.md)) |
| Object.SetProjectAllObjects( ProjectAllObjects ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ProjectAllObjects( &ProjectAllObjects ) | Получить свойство |
| --- | --- |
| Object.put_ProjectAllObjects( ProjectAllObjects ) | Установить свойство |
  
Примечание:

Свойство позволяет одновременно включить проецирование тел [ProjectBodies](iassociationviewelements_projectbodies.md), поверхностей [ProjectSurfaces](iassociationviewelements_projectsurfaces.md), кривых [ProjectCurves](iassociationviewelements_projectcurves.md) и точек [ProjectPoints](iassociationviewelements_projectpoints.md).

См. также [IAssociationViewElements::ProjectAllDesignations](iassociationviewelements_projectalldesignations.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |