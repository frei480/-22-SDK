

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Интерфейс IPropertyGroupBegin | Scroll [ [ [ ](ipropertygroupbegin_propers.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertycolor_width.md "К предыдущему разделу") |
| --- | --- |
  
Элемент Панели свойств - Начало группы контролов.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyGroupBegin](ipropertygroupbegin.md)

Примечание:

1\. Данный интерфейс позволяет объединить несколько контролов Панели свойств в группу. Контролы, добавленные после IPropertyGroupBegin, будут объединены в группу.

2\. Для завершения группы нужно добавить контрол [IPropertyGroupEnd.](ipropertygroupend.md)

3\. Группа иметь возможность сворачивать и прятать контролы, входящие в нее, если у группы признак [IPropertyGroupBegin::Expanding](ipropertygroupbegin_expanding.md) выставлен равным true.

4\. Данный интерфейс может быть получен от интерфейса коллекции элементов управления [IPropertyControls](ipropertycontrols.md) с помощью свойства [IPropertyControls::Item](ipropertycontrols_item.md) или метода [IPropertyControls::Add](ipropertycontrols_add.md) с последующим приведением интерфейса [IPropertyControl](ipropertycontrol.md) к данному интерфейсу с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

[IPropertyGroupBegin - свойства ](ipropertygroupbegin_propers.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |