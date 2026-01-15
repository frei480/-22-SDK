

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Группы ](bb2344629.md) > [Интерфейс IDrawingGroup ](idrawinggroup.md) > [IDrawingGroup - методы ](idrawinggroup_methods.md) AddObjects - Добавить объекты в группу | Scroll [ [ [ ](idrawinggroup_addregion.md "К следующему разделу")](idrawinggroup_methods.md "На уровень выше")](idrawinggroup_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawinggroup.md)

Синтаксис Automation:

BOOL AddObjects( VARIANT Objects );

Синтаксис COM:

HRESULT AddObjects( VARIANT Objects,

BOOL * Result );

Входные параметры:

| Objects | \- объект или массив объектов для добавления в группу ( VARIANT типа VT_DISPATCH или VT_ARRAY | VT_DISPATCH). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет добавить объекты в группу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |