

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyList ](ipropertylist.md) > [IPropertyList - методы ](ipropertylist_methods.md) Add - Добавить значение в список | Scroll [ [ [ ](ipropertylist_clearlist.md "К следующему разделу")](ipropertylist_methods.md "На уровень выше")](ipropertylist_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylist.md)

Синтаксис Automation:

void Add (const VARIANT& newVal);

Синтаксис COM:

HRESULT Add ([in]VARIANT newVal);

Входные параметры:

| newVal | \- новое значение в раскрывающемся списке. |
| --- | --- |
  
Примечание:

1\. Тип данных нового значения определяется типом элемента управления из перечисления [ControlTypeEnum](controltypeenum.md):

•для типа ksControlListInt используется тип long,

•для типа ksControlListReal используется тип double,

•для типа ksControlListStr ограничения на значение не накладываются,

•для типа ksControlListLength используется тип double,

•для типа ksControlListAngle используется тип double.

2\. В список можно добавить только уникальные значения. Если в списке уже есть значение, которое пытаются добавить повторно, то оно не будет добавлено.

3\. В список можно сразу передать массив значений. [Пример...](ipropertylist_add_example.md)

4\. См. также: [IPropertyControl::Value](ipropertycontrol_value.md) \- Значение элемента управления.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |