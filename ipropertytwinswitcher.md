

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyTwinSwitcher | Scroll [ [ [ ](ipropertytwinswitcher_propers.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertylinkbutton_addbutton.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс элемента Панели свойств - переключателя.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyTwinSwitcher](ipropertytwinswitcher.md)

Примечание:

1\. Интерфейс позволяет добавить элемент панели свойств - переключатель.

Для обозначения состояния контрола имеются две текстовых метки.

Первая метка задается свойством [IPropertyControl::Name](ipropertycontrol_name.md).

Вторая метка задается свойством [IPropertyTwinSwitcher::Label2](ipropertytwinswitcher_label2.md).

2\. Данный интерфейс может быть получен от интерфейса коллекции элементов управления [IPropertyControls](ipropertycontrols.md) с помощью свойства [IPropertyControls::Item](ipropertycontrols_item.md) или метода [IPropertyControls::Add](ipropertycontrols_add.md) с последующим приведением интерфейса [IPropertyControl](ipropertycontrol.md) к данному интерфейсу с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

[IPropertyTwinSwitcher - cвойства ](ipropertytwinswitcher_propers.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |