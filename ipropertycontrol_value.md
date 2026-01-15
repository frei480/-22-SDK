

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) Value - Значение элемента управления | Scroll [ [ [ ](ipropertycontrol_visible.md "К следующему разделу")](ipropertycontrol_props.md "На уровень выше")](ipropertycontrol_tips.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertycontrol.md)

Тип данных: VARIANT

Синтаксис Automation:

| Value = iObject.Value | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Value = Value | Установить свойство ([* ](1.md)) |
| Value = iObject.GetValue() | Получить свойство([**](2.md)) |
| iObject.SetValue (Value) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Value (&Value) | Получить свойство |
| --- | --- |
| iObject->put_Value (Value) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить значение элемента управления.

2\. Тип данных определяется типом элемента управления из перечисления [СontrolTypeEnum](controltypeenum.md):

•для типа ksControlListInt используется тип long,

•для типа ksControlListReal используется тип double,

•для типа ksControlEditStr ограничения на значение не накладываются,

•для типа ksControlEditAngle используется тип double,

•для типа ksControlEditLength используется тип double,

•для типа ksControlEditPoint используется тип VT_ARRAY | VT_R8 - на 2 значения координат.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |