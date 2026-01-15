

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IBoundariesObject ](iboundariesobject.md) > [IBoundariesObject - методы ](iboundariesobject_methods.md) AddBoundaries - Добавить объекты в границу | Scroll [ [ [ ](iboundariesobject_clear.md "К следующему разделу")](iboundariesobject_methods.md "На уровень выше")](iboundariesobject_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iboundariesobject.md)

Синтаксис Automation:

BOOL AddBoundaries( VARIANT Objects,

BOOL DeleteSource );

Синтаксис COM:

HRESULT AddBoundaries(VARIANT Objects,

BOOL DeleteSource,

BOOL * Result );

Входные параметры:

| Objects | \- массив SAFEARRAY | VT_DISPATCH объектов, добавляемых в границу, |
| --- | --- |
| DeleteSource | \- TRUE - удалить исходные объекты, \- FALSE - копировать исходные объекты. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет добавить объекты в границу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |