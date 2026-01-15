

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksPropertyManagerNotify/IPropertyManagerNotify ](kspropertymanagernotify.md) > [ksPropertyManagerNotify, IPropertyManagerNotify - события ](propertymanagernotify.md) DoubleClickItem - Двойной клик по элементу в списке | Scroll [ [ [ ](kspropertymanagernotify_getcontextmenutype.md "К следующему разделу")](propertymanagernotify.md "На уровень выше")](kspropertymanagernotify_controlcommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](propertymanagernotify.md)

Синтаксис Automation:

BOOL DoubleClickItem( IPropertyControl * Control, long Index );

Синтаксис COM :

HRESULT DoubleClickItem( IPropertyControl * Control, long Index, BOOL * Result );

Возвращаемое значение:

| TRUE | \- есть локальный результат, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Control | \- указатель на интерфейс элемента панели свойств [IPropertyControl](ipropertycontrol.md), |
| --- | --- |
| Index | \- индекс элемента в списке. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |