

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IFrameTreesManager ](iframetreesmanager.md) > [IFrameTreesManager - свойства ](iframetreesmanager_props.md) ActiveTab - Активная закладка | Scroll [ [ [ ](iframetreesmanager_tabvisible.md "К следующему разделу")](iframetreesmanager_props.md "На уровень выше")](iframetreesmanager_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iframetreesmanager.md)

Тип данных: IDispatch

Синтаксис Automation:

| ActiveTab = Object.ActiveTab | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ActiveTab = ActiveTab | Установить свойство ([* ](1.md)) |
| ActiveTab = Object.GetActiveTab() | Получить свойство ([**](2.md)) |
| Object.SetActiveTab( ActiveTab ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ActiveTab( &ActiveTab ) | Получить свойство |
| --- | --- |
| Object.put_ActiveTab( ActiveTab ) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить активность вкладки окна дерева документа.

2\. Для активизации закладки дерева документа системы КОМПАС нужно передать NULL.

3\. Для активизации закладки ActiveX библиотеки нужно передать указатель на интерфейс созданного функцией [AddTab](iframetreesmanager_addtab.md) ActiveX.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |