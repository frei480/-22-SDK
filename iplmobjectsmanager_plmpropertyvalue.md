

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Менеджер лицензий ](ap1981077.md) > [Интерфейс IPLMObjectsManager ](iplmobjectsmanager.md) > [IPLMObjectsManager- свойства ](iplmobjectsmanager_propers.md) PLMPropertyValue - Значение свойств в системе версионирования | Scroll [ [ [ ](iplmobjectsmanager_plmstatus.md "К следующему разделу")](iplmobjectsmanager_propers.md "На уровень выше")](iplmobjectsmanager_plmchange.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplmobjectsmanager.md)

Тип данных: VARIANT

Синтаксис Automation:

| PLMPropertyValue = Object.PLMPropertyValue( Property, FileName ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.PLMPropertyValue( Property, FileName ) = PLMPropertyValue | Установить свойство ([* ](1.md)) |
| PLMPropertyValue = Object.GetPLMPropertyValue( Property, FileName ) | Получить свойство ([**](2.md)) |
| Object.SetPLMPropertyValue( Property, FileName, PLMPropertyValue ) | Установить свойство ([* ](1.md)) |
  
Синтаксис COM:

| Object.get_PLMPropertyValue( Property, FileName, &PLMPropertyValue ) | Получить свойство |
| --- | --- |
| Object.put_PLMPropertyValue( Property, FileName, PLMPropertyValue ) | Установить свойство |
  
Входные параметры:

| Property | \- тип свойства из перечисления [ksPLMPropertyEnum](ksplmpropertyenum.md), |
| --- | --- |
| FileName | \- путь к файлу. |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |