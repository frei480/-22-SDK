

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Менеджер лицензий ](ap1981077.md) > [Интерфейс IPLMObjectsManager ](iplmobjectsmanager.md) > [IPLMObjectsManager - методы ](iplmobjectsmanager_methods.md) SetPLMPropertyAvailability - Управление отображением свойств Лоцман в окне “Параметры” | Scroll [ [ [ ](iplmobjectsmanager_setplmstatusattravailability.md "К следующему разделу")](iplmobjectsmanager_methods.md "На уровень выше")](iplmobjectsmanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplmobjectsmanager.md)

Синтаксис Automation:

BOOL SetPLMPropertyAvailability( ksPLMPropertyEnum Property, BOOL Available, BOOL Enabled, VARIANT ValueList );

Синтаксис COM:

HRESULT SetPLMPropertyAvailability( ksPLMPropertyEnum Property, BOOL Available, BOOL Enabled, VARIANT ValueList, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| Property | \- тип свойства из перечисления [ksPLMPropertyEnum](ksplmpropertyenum.md), |
| --- | --- |
| Available | \- включить отображение свойства, |
| Enabled | \- включить доступность изменения значения, |
| ValueList | \- список значений. |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |