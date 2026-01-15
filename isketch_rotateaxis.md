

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Эскиз ](bc2287727.md) > [Интерфейс ISketch ](isketch.md) > [ISketch - методы ](isketch_methods.md) RotateAxis - Сменить направление оси на противоположное | Scroll [ [ [ ](isketch_setlocation.md "К следующему разделу")](isketch_methods.md "На уровень выше")](isketch_getpoint3d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isketch.md)

Синтаксис Automation:

BOOL RotateAxis( ksObj3dTypeEnum axis );

Синтаксис COM:

HRESULT RotateAxis( ksObj3dTypeEnum axis, BOOL * Result);

Входной параметр:

| axis | \- тип оси из перечисления [ksObj3dTypeEnum](obj3dtype.md) (должны передаваться типы : o3d_axisOX o3d_axisOY ). |
| --- | --- |
  
Возвращаемое значение :

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет менять направления осей на противоположные.

2\. Для осей можно выбирать направляющие объекты (см. метод [ISketch::DirectingObject](isketch_directingobject.md) ,[ISketch::Vector3D](isketch_vector3d.md)).

3\. Можно выбрать направление для оси X или оси Y, третья ось ориентируется, исходя из положения оси Z и выбранной.

4\. Менять направление на противоположное можно только у выбранных осей.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |