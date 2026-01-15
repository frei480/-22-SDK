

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) Интерфейс IDrawingTable | Scroll [ [ [ ](idrawingtable_props.md "К следующему разделу")](bb3219840.md "На уровень выше")](icutline_y2.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс таблицы на чертеже.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IDrawingTable](idrawingtable.md)

[ITable](itable.md)

Примечание:

1\. Получить интерфейс можно, используя свойство интерфейса коллекции таблиц [IDrawingTables::DrawingTable](idrawingtables_drawingtable.md).

2\. Посредством вызова метода [IUnknown::QueryInterface](recomendation.md) интерфейс позволяет получить интерфейс сетки таблицы [ITable](itable.md).

3\. Для того, чтобы сузить текст в ячейке таблицы, необходимо:

•снять признак запрета на редактирование ячейки с помощью свойства [ICellFormat::ReadOnly](icellformat_readonly.md) и изменить текст,

•вызвать метод [IDrawingObject::Update,](idrawingobject_update.md)

•установить признак запрета на редактирование ячейки,

•вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[IDrawingTable - свойства ](idrawingtable_props.md)

[IDrawingTable - методы ](idrawingtable_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |