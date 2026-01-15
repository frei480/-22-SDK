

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IBranchs ](ibranchs.md) > [IBranchs - методы ](ibranchs_methods.md) AddBranchByPoint - Добавить прямолинейное ответвление | Scroll [ [ [ ](ibranchs_deletebranch.md "К следующему разделу")](ibranchs_methods.md "На уровень выше")](ibranchs_addbranch.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibranchs.md)

Синтаксис Automation:

BOOL AddBranchByPoint( long Index,

double X,

double Y );

Синтаксис COM:

HRESULT AddBranchByPoint( long Index,

double X,

double Y,

BOOL * Result );

Входные параметры:

| Index | \- индекс, с которым добавляется ответвление, |
| --- | --- |
| x, y | \- координаты точки целеуказания. |
  
Возвращаемое значение:

| TRUE | \- ответвление добавлено. |
| --- | --- |
  
Примечание:

Значения координат зависят от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |