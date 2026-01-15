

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyToolBar ](ipropertytoolbar.md) > [IPropertyToolBar - свойства ](ipropertytoolbar_props.md) ResModule - Модуль с ресурсами битмапов | Scroll [ [ [ ](ipropertytoolbar_methods.md "К следующему разделу")](ipropertytoolbar_props.md "На уровень выше")](ipropertytoolbar_buttonvisible.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertytoolbar.md)

Тип данных: VARIANT.

Синтаксис Automation:

| VARIANT ResModule = iObject.ResModule | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ResModule = ResModule | Установить свойство ([* ](1.md)) |
| VARIANT ResModule = iObject.GetResModule() | Получить свойство([**](2.md)) |
| iObject.SetResModule (ResModule) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ResModule (&ResModule) | Получить свойство |
| --- | --- |
| iObject->put_ResModule (ResModule) | Установить свойство |
  
Примечание:

1\. Значение свойства ResModule необходимо устанавливать до добавления кнопок.

2\. Модуль с ресурсами может быть задан строкой (имя файла ресурса) или значением типа long (идентификатор ресурса).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |