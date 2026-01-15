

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyMultiButton | Scroll [ [ [ ](ipropertymultibutton_props.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertylist_setvaluerange.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс элемента управления Панели свойств Набор кнопок.  
  
---  
  
Элемент панели свойств

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyMultiButton](ipropertymultibutton.md)

Примечание:

1\. Элемент управления состоит из набора кнопок определенного типа из перечисления [ButtonTypeEnum](buttontypeenum.md).

2\. Данный интерфейс можно получить через интерфейс коллекции элементов управления панели свойств [IPropertyControls](ipropertycontrols.md).

3\. При нажатии на одну из кнопок набора вызывается событие [ksPropertyManagerNotify::ControlCommand](kspropertymanagernotify_controlcommand.md).

4\. Для корректного отображения строки подсказки конкретной кнопки, задаваемой при помощи свойств [ButtonHint](ipropertymultibutton_buttonhint.md) или [ButtonTips](ipropertymultibutton_buttontips.md), необходимо задать строку подсказки для набора кнопок. Если текст подсказки набора не нужен или не имеет значения, эта строка может состоять, например, из одного пробела.

Подразделы:

[IPropertyMultiButton - свойства ](ipropertymultibutton_props.md)

[IPropertyMultiButton - методы ](ipropertymultibutton_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |