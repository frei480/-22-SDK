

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) > [Интерфейс IViews ](iviews.md) > [IViews - методы ](iviews_methods.md) AddStandartViews - Создать группу стандартных ассоциативных видов (добавить виды в коллекцию) | Scroll [ [ [ ](idrawingobject.md "К следующему разделу")](iviews_methods.md "На уровень выше")](iviews_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviews.md)

Синтаксис Automation:

BOOL AddStandartViews (BSTR FileName,

BSTR ProjectionName,

VARIANT ProjectionsTypes,

double X,

double Y,

double Scale,

double DX,

double DY );

Синтаксис COM:

HRESULT AddStandartViews (BSTR FileName,

BSTR ProjectionName,

VARIANT ProjectionsTypes,

double X,

double Y,

double Scale,

double DX,

double DY,

BOOL * Result);

Входные параметры:

| FileName | \- имя файла модели-источника для проекции, |
| --- | --- |
| ProjectionName | \- ориентация модели, |
| ProjectionsTypes | \- массив SAFEARRAY VT | VT_I4 типов проекций, |
| X, Y | \- точка привязки группы видов, |
| Scale | \- масштаб, |
| DX, DY | \- расстояние между видами. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |