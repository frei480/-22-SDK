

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Группы ](bb2344629.md) > [Интерфейс IDrawingGroup ](idrawinggroup.md) > [IDrawingGroup - свойства ](idrawinggroup_props.md) Objects - Получить массив объектов SAFEARRAY | VT_DISPATCH | Scroll [ [ [ ](idrawinggroup_objectscount.md "К следующему разделу")](idrawinggroup_props.md "На уровень выше")](idrawinggroup_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawinggroup.md)

Тип данных: VARIANT типа VT_ARRAY | VT_DISPATCH

Синтаксис Automation:

| Objects = Object.Objects | Получить свойство([* ](1.md)) |
| --- | --- |
| Objects = Object.GetObjects() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Objects( &Objects ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получать массив объектов, входящих в группу. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |