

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IRadialDimension ](iradialdimension.md) > [IRadialDimension - свойства ](iradialdimension_props.md) BaseObject - Опорный объект | Scroll [ [ [ ](iradialdimension_branchbegin.md "К следующему разделу")](iradialdimension_props.md "На уровень выше")](iradialdimension_angle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iradialdimension.md)

Тип данных: интерфейс [IDrawingObject](idrawingobject.md)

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

Если при создании размера задать опорный объект [IRadialDimension::BaseObject](iradialdimension_baseobject.md), то координаты центра [IRadialDimension::Xc](iradialdimension_xc.md)[IRadialDimension::Yc](iradialdimension_yc.md) и радиус [IRadialDimension::Radius](iradialdimension_radius.md) задавать не нужно. Данные свойства будут получены с опорного объекта.

В качестве опорного объекта может быть использована окружность или дуга окружности.

Чтобы разорвать связь с объектом, нужно установить значение свойства равным NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |