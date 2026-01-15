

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyList ](ipropertylist.md) > [IPropertyList - методы ](ipropertylist_methods.md) Find - Найти индекс строки в списке по значению | Scroll [ [ [ ](ipropertylist_setcurrentbyindex.md "К следующему разделу")](ipropertylist_methods.md "На уровень выше")](ipropertylist_clearlist.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylist.md)

Синтаксис Automation:

long Find (const VARIANT FAR& val);

Синтаксис COM:

HRESULT Find([in] VARIANT Val, [out, retval] long * PVal);

Входные параметры:

| val | \- значение в раскрывающемся списке. |
| --- | --- |
  
Возвращаемое значение:

| Индекс строки со значением val в списке | \- в случае успеха, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание:

Метод работает только на несортированном списке, см. [IPropertyList::Sort](ipropertylist_sort.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |