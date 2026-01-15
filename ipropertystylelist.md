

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyStyleList | Scroll [ [ [ ](ipropertystylelist_props.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertyspinedit_setvaluerange.md "К предыдущему разделу") |
| --- | --- |
  
Элемент Панели свойств - Комбобокс со стилем.  
  
---  
  
Элемент панели свойств

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyStyleList](ipropertystylelist.md)

Описание:

Интерфейс списка, из которого можно выбрать текущий стиль линии.

Примечания:

Данный интерфейс может быть получен от интерфейса коллекции элементов управления IPropertyControls с помощью свойства [IPropertyControls::Item](ipropertycontrols_item.md) или метода [IPropertyControls::Add](ipropertycontrols_add.md) с последующим приведением интерфейса [IPropertyContro](ipropertycontrol.md)l к данному интерфейсу с помощью метода [IUnknown::QueryInterface](recomendation.md).

Перечень линий, доступных для выбора, а также порядок следования линий в списке определяется настройкой фильтра линий, сделанной для текущего документа.

Кнопка Другой стиль позволяет выбрать стиль из внешней библиотеки, или из сформированного пользователем набора, или один из стилей, хранящихся в документе. Ее наличием можно управлять с помощью свойства [AnotherStyleBtnEnable](ipropertystylelist_anotherstylebtnenable.md).

Можно наполнить комбобокс только нужными стилями.

Подразделы:

[IPropertyStyleList - свойства ](ipropertystylelist_props.md)

[IPropertyStyleList - методы ](ipropertystylelist_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |