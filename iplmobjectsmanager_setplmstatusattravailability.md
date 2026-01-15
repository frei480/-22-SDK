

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Менеджер лицензий ](ap1981077.md) > [Интерфейс IPLMObjectsManager ](iplmobjectsmanager.md) > [IPLMObjectsManager - методы ](iplmobjectsmanager_methods.md) SetPLMStatusAttrAvailability - Установить доступность в настройках Дерева документа пункта меню “ЛОЦМАН Статус” | Scroll [ [ [ ](iplmobjectsmanager_setplmchangesattravailability.md "К следующему разделу")](iplmobjectsmanager_methods.md "На уровень выше")](iplmobjectsmanager_setplmpropertyavailability.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplmobjectsmanager.md)

Синтаксис Automation:

BOOL SetPLMStatusAttrAvailability( BOOL Available, BOOL Enabled );

Синтаксис COM :

HRESULT SetPLMStatusAttrAvailability( BOOL Available, BOOL Enabled, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Входные параметры:

| Available | \- доступность атрибута “ЛОЦМАН Статус” в контекстном меню настроек Дерева документа, |
| --- | --- |
| Enabled | \- видимость атрибутов “ЛОЦМАН Статус” в Дереве. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |