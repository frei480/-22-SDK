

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Группы ](bb2344629.md) > [Интерфейс IDrawingGroups ](idrawinggroups.md) > [IDrawingGroups - методы ](idrawinggroups_methods.md) Add - Создать новый элемент и добавить его в коллекцию | Scroll [ [ [ ](bb2345331.md "К следующему разделу")](idrawinggroups_methods.md "На уровень выше")](idrawinggroups_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawinggroups.md)

Синтаксис Automation:

LPDISPATCH Add( BOOL temp,

BSTR Name );

Синтаксис COM:

HRESULT Add( BOOL temp,

BSTR Name,

IDrawingGroup ** Result);

Входные параметры:

| temp | \- является ли группа временной, |
| --- | --- |
| Name | \- имя группы. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс группы [IDrawingGroup](idrawinggroup.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |