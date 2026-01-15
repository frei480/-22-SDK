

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyEditList | Scroll [ [ [ ](ipropertyeditlist_props.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertyedit_setvaluerange.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс элемента управления Панели свойств Список.  
  
---  
  
Элемент панели свойств

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyEditList](ipropertyeditlist.md)

[IPropertyToolBar](ipropertytoolbar.md)

Описание:

Позволяет управлять списком из Панели свойств.

Примечание:

1\. Данный интерфейс может быть получен от интерфейса коллекции элементов управления [IPropertyControls](ipropertycontrols.md) с помощью свойства [IPropertyControls::Item](ipropertycontrols_item.md) или метода [IPropertyControls::Add](ipropertycontrols_add.md) с последующим приведением интерфейса [IPropertyControl](ipropertycontrol.md) к данному интерфейсу с помощью метода [IUnknown::QueryInterface](recomendation.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif) ](recomendation.md)у данного интерфейса можно получить дополнительный интерфейс вида [IPropertyToolBar](ipropertytoolbar.md).

Подразделы:

[IPropertyEditList - свойства ](ipropertyeditlist_props.md)

[IPropertyEditList - методы ](ipropertyeditlist_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |