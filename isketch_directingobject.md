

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Эскиз ](bc2287727.md) > [Интерфейс ISketch ](isketch.md) > [ISketch - свойства ](isketch_props.md) DirectingObject - Направляющий объект для оси | Scroll [ [ [ ](isketch_edges.md "К следующему разделу")](isketch_props.md "На уровень выше")](isketch_coordinatesystem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isketch.md)

Тип данных: Указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| DirectingObject = Object.DirectingObject( Axis ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.DirectingObject( Axis ) = DirectingObject; | Установить свойство ([* ](1.md)) |
| DirectingObject = Object.GetDirectingObject( Axis ); | Получить свойство ([**](2.md)) |
| Object.SetDirectingObject( Axis, DirectingObject ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DirectingObject( Axis, &DirectingObject ); | Получить свойство |
| --- | --- |
| Object.put_DirectingObject( Axis, DirectingObject ); | Установить свойство |
  
Входные параметры:

| Axis | \- тип оси: o3d_axisOX - ось X, o3d_axisOY - ось Y |
| --- | --- |
  
Примечание:

1\. При указании базовой плоскости можно задать направляющий объект для оси X или оси Y.

2\. Направление второй оси будет определяться как векторное произведение оси Z, направленной по нормали к плоскости, и заданным направлением.

3\. Направление осей можно задать также параметрами вектора.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |