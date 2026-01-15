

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Подсветка и выделение объектов ](ba1952824.md) > [Интерфейс IChooseManager ](ichoosemanager.md) > [IChooseManager - свойства ](ichoosemanager_props.md) ChoosenObjects - Получить массив выделенных объектов в виде SAFEARRAY | VT_DISPATCH. | Scroll [ [ [ ](ichoosemanager_currentmanagertype.md "К следующему разделу")](ichoosemanager_props.md "На уровень выше")](ichoosemanager_choosecolor.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ichoosemanager.md)

Тип данных: VARIANT типа VT_ARRAY | VT_DISPATCH

Синтаксис Automation:

| ChoosenObjects = Object.ChoosenObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| ChoosenObjects = Object.GetChoosenObjects() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ChoosenObjects( &ChoosenObjects ) | Получить свойство |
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