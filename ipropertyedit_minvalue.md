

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyEdit ](ipropertyedit.md) > [IPropertyEdit - свойства ](ipropertyedit_props.md) MinValue - Минимальное значение | Scroll [ [ [ ](ipropertyedit_readonly.md "К следующему разделу")](ipropertyedit_props.md "На уровень выше")](ipropertyedit_maxvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyedit.md)

Тип данных: VARIANT

Синтаксис Automation:

| MinValue = iObject.MinValue | Получить свойство ([* ](1.md)) |
| --- | --- |
| MinValue = iObject.GetMinValue() | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_MinValue (&MinValue) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Тип данных определяется типом элемента управления из перечисления [ControlTypeEnum](controltypeenum.md):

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