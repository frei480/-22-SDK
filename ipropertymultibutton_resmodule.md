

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyMultiButton ](ipropertymultibutton.md) > [IPropertyMultiButton - свойства ](ipropertymultibutton_props.md) ResModule - Модуль с ресурсами значков | Scroll [ [ [ ](ipropertymultibutton_methods.md "К следующему разделу")](ipropertymultibutton_props.md "На уровень выше")](ipropertymultibutton_buttonvisible.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymultibutton.md)

Тип данных: VARIANT (long или BSTR)

Синтаксис Automation:

| ResModule = iObject.ResModule | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ResModule = ResModule | Установить свойство ([* ](1.md)) |
| ResModule = iObject.GetResModule() | Получить свойство([**](2.md)) |
| iObject.SetResModule (ResModule) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ResModule (&ResModule) | Получить свойство |
| --- | --- |
| iObject->put_ResModule (ResModule) | Установить свойство |
  
Значение свойства:

| HINSTANCE (тип значения long) или полный путь к файлу (тип значения BSTR) dll модуля, в котором находятся все необходимые ресурсы. |  |
| --- | --- |
  
Примечание:

Данное свойство позволяет установить или получить dll-модуль, из которого будут извлекаться значки для кнопок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |