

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс IArc | Scroll [ [ [ ](iarc_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](iregularpolygons_add.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс дуги.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IArc](iarc.md)

Описание:

Интерфейс позволяет получить дугу.

Примечание:

1\. Интерфейс можно получить у коллекции дуг, используя свойство [IArcs::Arc](iarcs_arc.md) или метод [IArcs::Add](iarcs_add.md).

2\. При создании дуговой оси можно использовать несколько способов построения.

•[По координатам](arcvar1.md),

•[По трем точкам](arcvar2.md),

•[По углам](arcvar3.md),

•[По точке и углу](arcvar4.md),

•[По углу, точке и радиусу](arcvar5.md),

•[По конечным точкам и углу](arcvar6.md),

•[Плавающий центр, вариант 1](arcvar7.md),

•[Плавающий центр, вариант 2](arcvar8.md).

3\. После задания параметров оси требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

4\. При изменении параметров зависимые параметры пересчитываются после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[IArc - свойства ](iarc_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |