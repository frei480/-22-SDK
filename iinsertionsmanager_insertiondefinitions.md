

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionsManager ](iinsertionsmanager.md) > [IInsertionsManager - свойства ](iinsertionsmanager_props.md) InsertionDefinitions - Описания фрагментов и видов | Scroll [ [ [ ](iinsertionsmanager_methods.md "К следующему разделу")](iinsertionsmanager_props.md "На уровень выше")](iinsertionsmanager_insertiondefinition.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertionsmanager.md)

Тип данных: VARIANT типа VT_ARRAY | VT_DISPATCH

Синтаксис Automation:

| InsertionDefinitions = Object.InsertionDefinitions | Получить свойство ([* ](1.md)) |
| --- | --- |
| InsertionDefinitions = Object.GetInsertionDefinitions() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_InsertionDefinitions( &InsertionDefinitions ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получать массив описаний фрагментов и видов. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |