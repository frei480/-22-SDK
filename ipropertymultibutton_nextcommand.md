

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyMultiButton ](ipropertymultibutton.md) > [IPropertyMultiButton - методы ](ipropertymultibutton_methods.md) NextCommand - Переключать кнопки по VK_TAB | Scroll [ [ [ ](ipropertyopticalprops.md "К следующему разделу")](ipropertymultibutton_methods.md "На уровень выше")](ipropertymultibutton_addbutton.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymultibutton.md)

Тип данных: BOOL.

Синтаксис Automation:

| nextCommand = iKompasObject.NextCommand | Получить свойство ([* ](1.md)) |
| --- | --- |
| iKompasObject.NextCommand = nextCommand | Установить свойство ([* ](1.md)) |
| nextCommand = iKompasObject.GetNextCommand() | Получить свойство([**](2.md)) |
| iKompasObject.SetNextCommand( nextCommand ) | Установить свойство ([**](2.md)) |
  
Примечание:

1\. Доступно только для кнопок типа и ksRadioButton из перечисления [ButtonTypeEnum](buttontypeenum.md).

2\. Позволяет получить и установить свойство переключения кнопок комбинацией CTLRTAB.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |