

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyManager ](ipropertymanager.md) > [IPropertyManager - свойства ](ipropertymanager_props.md) ResModule - Модуль с описанием пользовательской спецпанели | Scroll [ [ [ ](ipropertymanager_spectoolbar.md "К следующему разделу")](ipropertymanager_props.md "На уровень выше")](ipropertymanager_propertytabs.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymanager.md)

Тип данных: VARIANT ( LONG_PTR или BSTR).

Синтаксис Automation:

| ResModule = Object.ResModule | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ResModule = ResModule | Установить свойство ([* ](1.md)) |
| ResModule = Object.GetResModule() | Получить свойство([**](2.md)) |
| Object.SetResModule( ResModule ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ResModule( &ResModule ) | Получить свойство |
| --- | --- |
| Object.put_ResModule( ResModule ) | Установить свойство |
  
Значение свойства:

| HINSTANCE (тип значения LONG_PTR) | \- полный путь к файлу (тип значения BSTR) dll-модуля, в котором находятся все необходимые ресурсы. |
| --- | --- |
  
Примечание:

1\. HINSTANCE библиотеки нужно передать через VARIANT, как VT_I4 в Win32 и VT_I8 в x64.

Для правильного формирования _variant_t HINSTANCE нужно передавать через приведение к (LONG_PTR).

2\. Данное свойство позволяет установить или получить dll-модуль, в котором находится описание пользовательской спецпанели, (пример для пользовательских кнопок см. [IPropertyManager::SpecToolbarEx](ipropertymanager_spectoolbarex.md)).

3\. Свойство не используется при работе со шрифтовыми иконками

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |