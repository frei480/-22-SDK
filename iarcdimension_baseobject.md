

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IArcDimension ](iarcdimension.md) > [IArcDimension - свойства ](iarcdimension_props.md) BaseObject - Опорный объект | Scroll [ [ [ ](iarcdimension_dimensiontype.md "К следующему разделу")](iarcdimension_props.md "На уровень выше")](iarcdimension_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iarcdimension.md)

Тип данных: указатель на интерфейс [IDrawingObject](idrawingobject.md)

Синтаксис Automation:

| BaseObject = Object.BaseObject | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.BaseObject = BaseObject | Установить свойство ([* ](1.md)) |
| BaseObject = Object.GetBaseObject() | Получить свойство ([**](2.md)) |
| Object.SetBaseObject( BaseObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseObject( &BaseObject ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_BaseObject( BaseObject ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Если при создании размера задать опорный объект [IArcDimension::BaseObject](iarcdimension_baseobject.md), то значения свойств [IArcDimension::Xc](iarcdimension_xc.md), [IArcDimension::Yc](iarcdimension_yc.md), [IArcDimension::X1](iarcdimension_x1.md), [IArcDimension::Y1](iarcdimension_y1.md), [IArcDimension::X2](iarcdimension_x2.md), [IArcDimension::Y2](iarcdimension_y2.md), [IArcDimension::Direction](iarcdimension_direction.md) задавать не нужно. Данные свойства будут получены с исходных объектов. В качестве базового объекта может использоваться дуга окружности.

Чтобы разорвать связь с объектом, нужно установить значение свойства, равное NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |