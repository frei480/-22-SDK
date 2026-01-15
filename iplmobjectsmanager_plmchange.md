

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Менеджер лицензий ](ap1981077.md) > [Интерфейс IPLMObjectsManager ](iplmobjectsmanager.md) > [IPLMObjectsManager- свойства ](iplmobjectsmanager_propers.md) PLMChange - Отличие в системе версионирования | Scroll [ [ [ ](iplmobjectsmanager_plmpropertyvalue.md "К следующему разделу")](iplmobjectsmanager_propers.md "На уровень выше")](iplmobjectsmanager_propers.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplmobjectsmanager.md)

Тип данных: из перечисления [ksPLMChangesEnum](ksplmchangesenum.md).

Синтаксис Automation:

| PLMChange = Object.PLMChange( FileName ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.PLMChange( FileName ) = PLMChange | Установить свойство ([* ](1.md)) |
| PLMChange = Object.GetPLMChange( FileName ) | Получить свойство ([**](2.md)) |
| Object.SetPLMChange( FileName, PLMChange ) | Установить свойство ([* ](1.md)) |
  
Синтаксис COM:

| Object.get_PLMChange( FileName, &PLMChange ) | Получить свойство |
| --- | --- |
| Object.put_PLMChange( FileName, PLMChange ) | Установить свойство |
  
Входные параметры:

| BSTR | \- FileName - имя файла. |
| --- | --- |
  
Примечание

Свойство позволяет получить/установить признак отличия объектов версионирования по имени файла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |