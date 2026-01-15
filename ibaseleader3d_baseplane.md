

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IBaseLeader3D ](ibaseleader3d.md) > [IBaseLeader3D - свойства ](ibaseleader3d_props.md) BasePlane - Базовая плоскость | Scroll [ [ [ ](ibaseleader3d_positionobject.md "К следующему разделу")](ibaseleader3d_props.md "На уровень выше")](ibaseleader3d_arrowtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibaseleader3d.md)

Тип данных: из перечисления [ksObj3dTypeEnum](obj3dtype.md)

Значения свойства:

| o3d_unknown | 0 | Неизвестный |
| --- | --- | --- |
| o3d_planeXOY | 1 | Плоскость XOY |
| o3d_planeXOZ | 2 | Плоскость XOZ |
| o3d_planeYOZ | 3 | Плоскость YOZ |
  
Синтаксис Automation:

| BasePlane = Object.BasePlane | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BasePlane = BasePlane | Установить свойство ([* ](1.md)) |
| BasePlane = Object.GetBasePlane() | Получить свойство ([**](2.md)) |
| Object.SetBasePlane( BasePlane ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BasePlane( &BasePlane ) | Получить свойство |
| --- | --- |
| Object.put_BasePlane( BasePlane ) | Установить свойство |
  
Примечание.

Свойство позволяет устанавливать и получать тип плоскости из перечисления [ksObj3dTypeEnum](obj3dtype.md), в которой располагается объект.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |