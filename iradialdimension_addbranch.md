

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IRadialDimension ](iradialdimension.md) > [IRadialDimension - методы ](iradialdimension_methods.md) AddBranch - Добавить ответвление для объекта | Scroll [ [ [ ](iradialdimension_addbranchbyarcparam.md "К следующему разделу")](iradialdimension_methods.md "На уровень выше")](iradialdimension_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iradialdimension.md)

Синтаксис Automation:

BOOL AddBranch( BOOL BranchBegin,

IDrawingObject * BranchObject );

Синтаксис COM:

HRESULT AddBranch( BOOL BranchBegin,

IDrawingObject * BranchObject,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| BranchBegin | \- строить от начала полки, |
| --- | --- |
| BranchObject | \- опорный объект. |
  
Метод позволяет добавить ответвление, используя опорный объект.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |