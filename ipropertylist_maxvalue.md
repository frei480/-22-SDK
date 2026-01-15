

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyList ](ipropertylist.md) > [IPropertyList - свойства ](ipropertylist_props.md) MaxValue - Максимальное значение | Scroll [ [ [ ](ipropertylist_minvalue.md "К следующему разделу")](ipropertylist_props.md "На уровень выше")](ipropertylist_step.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylist.md)

Тип данных: VARIANT (long или double).

Синтаксис Automation:

| MaxValue = iObject.MinValue | Получить свойство ([* ](1.md)) |
| --- | --- |
| MaxValue = iObject.GetMinValue() | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_MaxValue (&MaxValue) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Тип данных определяется типом элемента управления из перечисления [ControlTypeEnum](controltypeenum.md):

•для типа ksControlListInt используется тип long,

•для типа ksControlListReal используется тип double,

•для типа ksControlListStr ограничения на значение не накладываются,

•для типа ksControlListLength используется тип double,

•для типа ksControlListAngle используется тип double.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |