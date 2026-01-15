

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksPropertyManagerNotify/IPropertyManagerNotify ](kspropertymanagernotify.md) > [ksPropertyManagerNotify, IPropertyManagerNotify - события ](propertymanagernotify.md) SelectItem - Элемент списка выделен | Scroll [ [ [ ](kspropertymanagernotify_checkitem.md "К следующему разделу")](propertymanagernotify.md "На уровень выше")](kspropertymanagernotify_processdeactivate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](propertymanagernotify.md)

Синтаксис Automation:

BOOL SelectItem (LPUNKNOWN Control, long Index, BOOL Select);

Синтаксис COM:

BOOL SelectItem (LPUNKNOWN Control, long Index, BOOL Select);

Входные параметры:

| Control | \- указатель на указатель на интерфейс элемента Панели свойств [IPropertyControl](ipropertycontrol.md), |
| --- | --- |
| Index | \- индекс строки в раскрывающемся списке, |
| Select | \- тип объекта: TRUE - комментарий, системная клавиша, FALSE - базовый объект. |
  
Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Примечание:

Индекс события задан в перечислении событий Панели свойств [ksPropertyManagerNotifyEnum](kspropertymanagernotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |