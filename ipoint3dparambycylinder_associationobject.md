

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3DParamByCylinder ](ipoint3dparambycylinder.md) > [IPoint3DParamByCylinder - свойства ](ipoint3dparambycylinder_props.md) AssociationObject - Опорный объект | Scroll [ [ [ ](ipoint3dparambycylinder_r.md "К следующему разделу")](ipoint3dparambycylinder_props.md "На уровень выше")](ipoint3dparambycylinder_a.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3dparambycylinder.md)

Тип данных: указатель на интерфейс объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| AssociationObject = Object.AssociationObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.AssociationObject = AssociationObject | Установить свойство ([* ](1.md)) |
| AssociationObject = Object.GetAssociationObject() | Получить свойство ([**](2.md)) |
| Object.SetAssociationObject( AssociationObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AssociationObject( &AssociationObject ) | Получить свойство |
| --- | --- |
| Object.put_AssociationObject( AssociationObject ) | Установить свойство |
  
Свойство позволяет связать точку с точечным объектом.

Примечание:

Если точка связана с точечным объектом, то координаты недоступны для изменения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |