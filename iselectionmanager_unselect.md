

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Подсветка и выделение объектов ](ba1952824.md) > [Интерфейс ISelectionManager ](iselectionmanager.md) > [ISelectionManager - методы ](iselectionmanager_methods.md) Unselect - Снять выделение объекта | Scroll [ [ [ ](iselectionmanager_unselectall.md "К следующему разделу")](iselectionmanager_methods.md "На уровень выше")](iselectionmanager_select.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iselectionmanager.md)

Синтаксис Automation:

BOOL Unselect( VARIANT Objects );

Синтаксис COM:

HRESULT Unselect( VARIANT Objects,

BOOL * Result );

Входные параметры:

| Objects | \- объект или массив объектов, с которых нужно снять выделение ( VARIANT типа VT_DISPATCH или VT_ARRAY | VT_DISPATCH ). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет снять выделение объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |