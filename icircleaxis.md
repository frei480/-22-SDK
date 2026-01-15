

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) Интерфейс ICircleAxis | Scroll [ [ [ ](icircleaxis_props.md "К следующему разделу")](bb2362006.md "На уровень выше")](iarcaxis_y3.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс круговой координационной оси.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IBuildingAxis](ibuildingaxis.md)

[ICircleAxis](icircleaxis.md)

Описание:

Интерфейс позволяет получать и изменять свойства круговой строительной оси.

Примечание:

1\. Получить интерфейс строительной оси можно, используя методы коллекции строительных осей [IBuildingAxes::BuildingAxis](ibuildingaxes_buildingaxis.md), [IBuildingAxes::Add](ibuildingaxes_add.md).

2\. При создании дуговой оси необходимо задать следующие параметры:

•координаты центра [XC](icircleaxis_xc.md); [YC](icircleaxis_yc.md),

•радиус [Radius](icircleaxis_radius.md).

3\. После задания параметров оси требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

4\. При изменении параметров зависимые параметры пересчитываются после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[ICircleAxis - свойства ](icircleaxis_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |