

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMultiTextLeader ](imultitextleader.md) > [IMultiTextLeader - свойства ](imultitextleader_props.md) BranchY - Координата конечной точки ответвления по оси Y | Scroll [ [ [ ](imultitextleader_form.md "К следующему разделу")](imultitextleader_props.md "На уровень выше")](imultitextleader_branchx.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultitextleader.md)

Тип данных: double

Синтаксис Automation:

| BranchY = iObject.BranchY( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.BranchY = BranchY( Index ) | Установить свойство ([* ](1.md)) |
| BranchY = iObject.GetBranchY( Index ) | Получить свойство ([**](2.md)) |
| iObject.SetBranchY( Index, BranchY ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BranchY( Index, &BranchY ) | Получить свойство |
| --- | --- |
| iObject->put_BranchY( Index, BranchY ) | Установить свойство |
  
Входные параметры:

| Index | \- индекс объекта (long ). |
| --- | --- |
  
Примечание:

1\. Свойство позволяет установить и получить координату конечной точки ответвления по оси Y.

2\. Значения координат пересчитываются в зависимости от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |