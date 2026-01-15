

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) Интерфейс IPropertyControl | Scroll [ [ [ ](ipropertycontrol_props.md "К следующему разделу")](ap2037561.md "На уровень выше")](ap2037561.md "К предыдущему разделу") |
| --- | --- |
  
Базовый интерфейс элемента управления Панели свойств.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IPropertyControl](ipropertycontrol.md)

[IPropertyControl1](ipropertycontrol1.md)

Описание:

При изменении библиотечных элементов управления система передает управление библиотеке посредством вызовов соответствующих событий. Данный интерфейс является базовым для всех элементов управления Панели свойств. Все элементы управления из [СontrolTypeEnum](controltypeenum.md) являются наследниками от IPropertyControl.

Примечание:

1\. Имя выводится рядом с элементом управления (в зависимости от настроек Панели свойств). Если имя не задано или задана пустая строка, имя выводиться не будет.

2\. Подсказки для элемента управления устанавливаются функциями [Hint](ipropertycontrol_hint.md) и [Tips](ipropertycontrol_tips.md).

3\. Идентификатор элемента управления, установленный методом [Id](ipropertycontrol_id.md), будет приходить в событиях от данного элемента управления, как параметр.

4\. Данный интерфейс может быть получен от интерфейса коллекции элементов управления [IPropertyControls](ipropertycontrols.md) с помощью свойства [IPropertyControls::Item](ipropertycontrols_item.md) или метода [IPropertyControls::Add](ipropertycontrols_add.md).

5\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить дополнительный интерфейс [IPropertyControl1](ipropertycontrol1.md).

Подразделы:

[IPropertyControl - свойства ](ipropertycontrol_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |