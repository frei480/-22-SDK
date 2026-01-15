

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс IConjunctivePoint ](iconjunctivepoint.md) > [IConjunctivePoint - свойства ](iconjunctivepoint_props.md) Axis - Получить ось присоединительной точки | Scroll [ [ [ ](iconjunctivepoint_buildingtype.md "К следующему разделу")](iconjunctivepoint_props.md "На уровень выше")](iconjunctivepoint_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconjunctivepoint.md)

Тип данных: указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| Axis = Object.Axis(type) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Axis = Object.GetAxis(type) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ObjectX( type, &ObjectX ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| type | \- тип запрашиваемой оси из перечисления [ksObj3dTypeEnum](obj3dtype.md), допустимыми значениями являются следующие: \- o3d_axisOX - ось со стрелкой, \- o3d_axisOY - ось без стрелки. |
| --- | --- |
  
Возвращаемое значение:

| указатель на ось | \- в случае успеха, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание.

1\. Свойство позволяет получить указатель на интерфейс оси присоединительной точки в соответствии с переданным типом.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |