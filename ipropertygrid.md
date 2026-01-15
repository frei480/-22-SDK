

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyGrid | Scroll [ [ [ ](ipropertygrid_props.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertyfilename_width.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс элемента управления Панели свойств типа Сетка.  
  
---  
  
Элемент панели свойств

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyGrid](ipropertygrid.md)

[IPropertyToolBar](ipropertytoolbar.md)

Примечание:

1\. Данный интерфейс можно получить через коллекцию элементов управления Панели свойств [IPropertyControls](ipropertycontrols.md).

2\. После создания элемента управления и вывода его на экран все изменения вносимые с помощью свойств и методов данного интерфейса вступят в силу только после вызова метода [UpdateParam](ipropertygrid_updateparam.md).

3\. Для IPropertyGrid можно создавать панели команд. Для создания команд в IPropertyGrid добавлена поддержка интерфейса [IPropertyToolBar](ipropertytoolbar.md). Этот дополнительный интерфейс вида можно получить у интерфейса IPropertyGrid посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md).

4\. Для IPropertyGrid поддерживаются события менеджера панели свойств [ChangeControlValue](kspropertymanagernotify_changecontrolvalue.md), [ControlCommand](kspropertymanagernotify_controlcommand.md), [SelectItem](kspropertymanagernotify_selectitem.md).

Подразделы:

[IPropertyGrid - свойства ](ipropertygrid_props.md)

[IPropertyGrid - методы ](ipropertygrid_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |