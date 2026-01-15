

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Контейнер ](bc2278809.md) > [Интерфейс IModelContainer ](imodelcontainer.md) > [IModelContainer - свойства ](imodelcontainer_props.md) Objects - Трехмерные объекты, входящие в состав данного объекта | Scroll [ [ [ ](imodelcontainer_points3d.md "К следующему разделу")](imodelcontainer_props.md "На уровень выше")](imodelcontainer_moldcavities.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelcontainer.md)

Тип данных: VARIANT

Синтаксис Automation:

| Objects = iObject.Objects(ObjType) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Objects = iObject.GetObjects(ObjType) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Objects( &Objects ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| ObjType | \- тип трехмерных объектов из перечисления [KompasAPIObjectTypeEnum.](kompasapiobjecttypeenum.md) |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Коллекция объектов возвращается в виде массива SAFEARRAY объектов LPDISPATCH (VT_ARRAY | VT_DISPATCH). Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |