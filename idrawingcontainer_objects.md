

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IDrawingContainer ](idrawingcontainer.md) > [IDrawingContainer - свойства ](idrawingcontainer_props.md) Objects - Массив SAFEARRAY объектов, входящих в состав данного объекта вида | Scroll [ [ [ ](idrawingcontainer_oledrawingobjects.md "К следующему разделу")](idrawingcontainer_props.md "На уровень выше")](idrawingcontainer_nurbsesbypoints.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingcontainer.md)

Массив SAFEARRAY объектов, входящих в состав данного объекта вида.

Тип данных: VARIANT

Синтаксис Automation:

| Objects = iObject.Objects( ObjType ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Objects = iObject.GetObjects( ObjType ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Objects(&Objects( ObjType )) | Получить свойство |
| --- | --- |
  
Входные параметры:

| ObjType | Тип объекта VARIANT. |
| --- | --- |
  
Примечание:

Типы объектов могут быть из перечисления [DrawingObjectTypeEnum](drawingobjecttypeenum.md). Если Null – все объекты.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |