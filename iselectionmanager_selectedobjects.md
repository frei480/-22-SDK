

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Подсветка и выделение объектов ](ba1952824.md) > [Интерфейс ISelectionManager ](iselectionmanager.md) > [ISelectionManager - свойства ](iselectionmanager_props.md) SelectedObjects - Получить массив выделенных объектов в виде SAFEARRAY | VT_DISPATCH | Scroll [ [ [ ](iselectionmanager_methods.md "К следующему разделу")](iselectionmanager_props.md "На уровень выше")](iselectionmanager_props.md "К предыдущему разделу") |
| --- | --- |
  
Тип данных: VARIANT типа VT_ARRAY | VT_DISPATCH

[Интерфейс...](iselectionmanager.md)

Синтаксис Automation:

| SelectedObjects = Object.SelectedObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| SelectedObjects = Object.GetSelectedObjects() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SelectedObjects( &SelectedObjects ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получать массив выделенных объектов. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |