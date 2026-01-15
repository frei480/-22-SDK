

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyMultiButton ](ipropertymultibutton.md) > [IPropertyMultiButton - свойства ](ipropertymultibutton_props.md) ButtonHint - Строка подсказки для кнопки | Scroll [ [ [ ](ipropertymultibutton_buttoniconfont.md "К следующему разделу")](ipropertymultibutton_props.md "На уровень выше")](ipropertymultibutton_buttonenable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymultibutton.md)

Тип данных: BSTR

Синтаксис Automation:

| ButtonHint = iObject.ButtonHint (btnID) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ButtonHint (btnID) = ButtonHint | Установить свойство ([* ](1.md)) |
| ButtonHint = iObject.GetButtonHint (btnID) | Получить свойство([**](2.md)) |
| iObject.SetButtonHint (btnID, ButtonHint) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ButtonHint (btnID, &ButtonHint) | Получить свойство |
| --- | --- |
| iObject->put_ButtonHint (btnID, ButtonHint) | Установить свойство |
  
Входные параметры:

| btnID | \- идентификатор кнопки. |
| --- | --- |
  
Примечание:

1\. Данное свойство позволяет установить или получить строку подсказки для кнопки с идентификатором btnID.

2\. Для корректного отображения строки подсказки конкретной кнопки необходимо задать строку подсказки для набора кнопок. Если текст подсказки набора не нужен или не имеет значения, эта строка может состоять, например, из одного пробела.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |