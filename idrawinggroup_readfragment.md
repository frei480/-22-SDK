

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Группы ](bb2344629.md) > [Интерфейс IDrawingGroup ](idrawinggroup.md) > [IDrawingGroup - методы ](idrawinggroup_methods.md) ReadFragment - Добавить объекты в группу из фрагмента | Scroll [ [ [ ](idrawinggroup_readfromclip.md "К следующему разделу")](idrawinggroup_methods.md "На уровень выше")](idrawinggroup_open.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawinggroup.md)

Синтаксис Automation:

BOOL ReadFragment( BSTR FileName,

BOOL CurentLayer,

double XBase,

double YBase,

double Scale,

double Angle,

BOOL ScaleProjLinesSize );

Синтаксис COM:

HRESULT ReadFragment( BSTR FileName,

BOOL CurentLayer,

double XBase,

double YBase,

double Scale,

double Angle,

BOOL ScaleProjLinesSize,

BOOL * Result );

Входные параметры:

| FileName | \- имя файла фрагмента, |
| --- | --- |
| CurentLayer | \- тип размещения по слоям FALSE - на свои слои, TRUE - в текущий слой, |
| XBase, YBase | \- координаты базовой точки в СК вида, |
| Scale | \- масштаб, |
| Angle | \- угол поворота в СК вида, |
| ScaleProjLinesSize | \- масштабировать ли проекционные линии. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет добавить объекты в группу из фрагмента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |