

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ILineSegments ](ilinesegments.md) > [ILineSegments - методы ](ilinesegments_methods.md) Add - Создать отрезок и добавить его в коллекцию | Scroll [ [ [ ](imultilines.md "К следующему разделу")](ilinesegments_methods.md "На уровень выше")](ilinesegments_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinesegments.md)

Синтаксис Automation:

LPDISPATCH Add;

Синтаксис COM:

HRESULT Add( [out, retval] ILineSegment** Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ILineSegment](ilinesegment.md) отрезка. |
| --- | --- |
  
Примечание:

Метод позволяет добавить отрезок в коллекцию. После получения нового интерфейса нужно задать параметры отрезка и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |