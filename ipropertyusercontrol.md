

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyUserControl | Scroll [ [ [ ](ipropertyusercontrol_props.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertytextbutton.md "К предыдущему разделу") |
| --- | --- |
  
[События...](kspropertyusercontrolnotify.md)

Интерфейс элемента управления Панели свойств Пользовательский элемент управления.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyUserControl](ipropertyusercontrol.md)

Данный элемент управления позволяет отображать на Панели свойств нестандартные элементы управления и их наборы. В качестве вложенного нестандартного элемента управления используется элемент управления OCX. Используемый элемент управления OCX должен быть зарегистрирован в реестре Windows.

После создания элемента управления OCX библиотеке посылается событие [ksPropertyUserControlNotify::CreateOCX](kspropertyusercontrolnotify_createocx.md). В этом событии передается Dispatch-интерфейс элемента управления OCX и библиотека может подписаться на события от этого элемента управления.

Перед удалением элемента управления OCX библиотеке посылается событие [ksPropertyUserControlNotify::DestroyOCX](kspropertyusercontrolnotify_destroyocx.md). При обработке этого события библиотека должна отписаться от событий этого элемента управления.

Примечание:

Данный интерфейс можно получить через коллекцию элементов управления Панели свойств [IPropertyControls](ipropertycontrols.md).

Подразделы:

[IPropertyUserControl - свойства ](ipropertyusercontrol_props.md)

[IPropertyUserControl - методы ](ipropertyusercontrol_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |