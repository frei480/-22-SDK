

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksPropertyManagerNotify/IPropertyManagerNotify ](kspropertymanagernotify.md) > [ksPropertyManagerNotify, IPropertyManagerNotify - события ](propertymanagernotify.md) GetContextMenuType - CLLBACK для получения типа контекстного меню | Scroll [ [ [ ](kspropertymanagernotify_fillcontextpanel.md "К следующему разделу")](propertymanagernotify.md "На уровень выше")](kspropertymanagernotify_doubleclickitem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](propertymanagernotify.md)

Синтаксис Automation:

BOOL GetContextMenuType( long LX, long LY, long * ContextMenuType );

Синтаксис COM:

HRESULT GetContextMenuType( long LX, long LY, long * ContextMenuType, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| LX | \- координаты курсора, |
| --- | --- |
| LY | \- координаты курсора. |
| ContextMenuType | \- тип контекстного меню. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |