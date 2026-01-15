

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс IApplication ](iapplication.md) > [IApplication - методы ](iapplication_methods.md) ExecuteKompasCommand - Выполнить команду системы КОМПАС | Scroll [ [ [ ](iapplication_getsystemversion.md "К следующему разделу")](iapplication_methods.md "На уровень выше")](iapplication_createpropertymanager.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplication.md)

Синтаксис Automation:

BOOL ExecuteKompasCommand (long commandID, BOOL post);

Синтаксис COM:

HRESULT ExecuteKompasCommand (long commandID, BOOL post, BOOL * retval);

Входные параметры:

| commandID | \- константа из перечисления [ProcessTypeEnum](processtypeenum.md) или [ksKompasCommandEnum](kskompascommandenum.md). |
| --- | --- |
| post | \- true - запуск команды через PostMessage, \- false - через SendMessage. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи, |
| --- | --- |
| FALSE | \- в случае ошибки. |
  
Примечание:

1\. Проверить доступность команды можно с помощью функции [IApplication::IsKompasCommandEnable](iapplication_iskompascommandenable.md).

2\. Проверить, нажата ли в данный момент кнопка команды, можно с помощью [IApplication::IsKompasCommandCheck](iapplication_iskompascommandcheck.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |