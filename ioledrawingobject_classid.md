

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IOleDrawingObject ](ioledrawingobject.md) > [IOleDrawingObject - свойства ](ioledrawingobject_props.md) ClassId - Идентификатор объекта | Scroll [ [ [ ](ioledrawingobject_filename.md "К следующему разделу")](ioledrawingobject_props.md "На уровень выше")](ioledrawingobject_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ioledrawingobject.md)

Тип данных: BSTR

Синтаксис Automation:

| ClassId = Object.ClassId | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ClassId = ClassId | Установить свойство ([* ](1.md)) |
| ClassId = Object.GetClassId() | Получить свойство ([**](2.md)) |
| Object.SetClassId( ClassId ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ClassId( &ClassId ) | Получить свойство |
| --- | --- |
| Object.put_ClassId( ClassId ) | Установить свойство |
  
Примечание:

1\. Свойство позволяет устанавливать и получать идентификатор OLE-объекта.

2\. Значение свойства нельзя изменить после создания OLE-объекта.

3\. Если задано ClassId, объект вставляется телом, тип объекта определяется по ClassId.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |