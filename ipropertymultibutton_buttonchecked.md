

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyMultiButton ](ipropertymultibutton.md) > [IPropertyMultiButton - свойства ](ipropertymultibutton_props.md) ButtonChecked - Нажатие кнопки | Scroll [ [ [ ](ipropertymultibutton_buttonenable.md "К следующему разделу")](ipropertymultibutton_props.md "На уровень выше")](ipropertymultibutton_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymultibutton.md)

Тип данных: BOOL.

Синтаксис Automation:

| ButtonChecked = iObject.ButtonChecked (btnID) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ButtonChecked (btnID) = ButtonChecked | Установить свойство ([* ](1.md)) |
| ButtonChecked = iObject.GetButtonChecked (btnID) | Получить свойство([**](2.md)) |
| iObject.SetButtonChecked (btnID, ButtonChecked) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ButtonChecked (btnID, &ButtonChecked) | Получить свойство |
| --- | --- |
| iObject->put_ButtonChecked (btnID, ButtonChecked) | Установить свойство |
  
Входные параметры:

| btnID | \- идентификатор кнопки. |
| --- | --- |
  
Значение свойства:

| TRUE | \- кнопка нажата, |
| --- | --- |
| FALSE | \- кнопка не нажата. |
  
Примечание:

Доступно только для кнопок типа ksCheckButton и ksRadioButton из перечисления [ButtonTypeEnum](buttontypeenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |