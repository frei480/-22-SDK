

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - свойства ](ipart7_props.md) DefaultObject - Получить предопределенные элементы (плоскости, ось и СК) | Scroll [ [ [ ](ipart7_density.md "К следующему разделу")](ipart7_props.md "На уровень выше")](ipart7_createspcobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Тип данных: указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| DefaultObject = Object.DefaultObject( Type ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| DefaultObject = Object.GetDefaultObject( Type ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DefaultObject( &Type ) | Получить свойство |
| --- | --- |
  
Входной параметр:

| Type | \- тип объекта - константа из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Типы объектов (Type):

| o3d_planeXOY | 1 | плоскость XOY, |
| --- | --- | --- |
| o3d_planeXOZ | 2 | плоскость XOZ, |
| o3d_planeYOZ | 3 | плоскость YOZ, |
| o3d_pointCS | 4 | точка начала системы координат, |
| o3d_axisOX | 71 | ось OX, |
| o3d_axisOY | 72 | ось OY, |
| o3d_axisOZ | 73 | ось OZ. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |