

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksSetDebugMessagesMode - Включить/выключить режим автоматического вывода сообщений о результатах работы библиотеки | Scroll [ [ [ ](ksslidebackground.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](ksinitfilepreviewfuncw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksSetDebugMessagesMode](kompasobject_kssetdebugmessagesmode.md)

Синтаксис:

int LIB_FUNC ksSetDebugMessagesMode( int debugMode );

Входной параметр:

| debugMode | \- флаг состояния режима (1 - включить, 0 - выключить). |
| --- | --- |
  
Возвращаемое значение:

|  | \- предыдущее состояние флага режима. |
| --- | --- |
  
Примечание

1\. При включенном режиме сообщения выдаются сразу после возникновении ошибки.

2\. Данной функцией рекомендуется пользоваться только в режиме отладки библиотеки.

3\. Дополнительно о работе с ошибками библиотеки см. [ReturnResult](returnresult.md) (для Automation - [KompasObject::ksReturnResult](kompasobject_ksreturnresult.md)).

4\. После показа сообщения, если ошибка не является фатальной, флаг ошибки сбрасывается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |