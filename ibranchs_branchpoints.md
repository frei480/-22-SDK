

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IBranchs ](ibranchs.md) > [IBranchs - свойства ](ibranchs_props.md) BranchPoints - Массив SAFEARRAY координат точек ответвления | Scroll [ [ [ ](ibranchs_branchpointscount.md "К следующему разделу")](ibranchs_props.md "На уровень выше")](ibranchs_branchcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibranchs.md)

Тип данных: VARIANT типа VT_ARRAY | VT_R8

Синтаксис Automation:

| BranchPoints = Object.BranchPoints( Index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.BranchPoints( Index ) = BranchPoints | Установить свойство ([* ](1.md)) |
| BranchPoints = Object.GetBranchPoints( Index ) | Получить свойство ([**](2.md)) |
| Object.SetBranchPoints( Index, BranchPoints ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BranchPoints( Index, &BranchPoints ) | Получить свойство |
| --- | --- |
| Object.put_BranchPoints( Index, BranchPoints ) | Установить свойство |
  
Примечание:

1\. Координаты точек в массиве лежат в следующей последовательности: x0, y0, x1, y1, ...xi, yi.

2\. Значения координат зависят от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |