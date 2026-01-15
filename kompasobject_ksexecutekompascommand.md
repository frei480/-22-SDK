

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksExecuteKompasCommand - Выполнить команду системы КОМПАС | Scroll [ [ [ ](kompasobject_ksexecutekompaslibrarycommand.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksexecdialspecialsymbol.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksExecuteKompasCommand](ksexecutekompascommand.md).

Синтаксис Automation:

BOOL ksExecuteKompasCommand (long commandID, BOOL post);

Входные параметры:

| commandID | \- константа из перечисления [ProcessTypeEnum](processtypeenum.md) или [ksKompasCommandEnum](kskompascommandenum.md), |
| --- | --- |
| post | \- true - запуск команды через PostMessage, \- false - через SendMessage. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи, |
| --- | --- |
| FALSE | \- в случае ошибки. |
  
Примечание:

1\. Проверить доступность команды можно с помощью функции [KompasObject::ksIsKompasCommandEnable](kompasobject_ksiskompascommandenable.md).

2\. Проверить, нажата ли в данный момент кнопка команды, можно с помощью [KompasObject::ksIsKompasCommandCheck](kompasobject_ksiskompascommandcheck.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |