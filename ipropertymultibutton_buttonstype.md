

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyMultiButton ](ipropertymultibutton.md) > [IPropertyMultiButton - свойства ](ipropertymultibutton_props.md) ButtonsType - Тип кнопок | Scroll [ [ [ ](ipropertymultibutton_buttonvisible.md "К следующему разделу")](ipropertymultibutton_props.md "На уровень выше")](ipropertymultibutton_buttontips.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymultibutton.md)

Тип данных: тип кнопок из перечисления [ButtonTypeEnum](buttontypeenum.md).

Синтаксис Automation:

| ButtonsType = iObject.ButtonsType | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ButtonsType = ButtonsType | Установить свойство ([* ](1.md)) |
| ButtonsType = iObject.GetButtonsType() | Получить свойство([**](2.md)) |
| iObject.SetButtonsType (ButtonsType) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ButtonsType (&ButtonsType) | Получить свойство |
| --- | --- |
| iObject->put_ButtonsType (ButtonsType) | Установить свойство |
  
Примечание:

Изменить тип кнопок можно только до создания элемента управления, то есть до запуска процесса у процессных параметров или до вызова метода [IPropertyManager::ShowTabs](ipropertymanager_showtabs.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |