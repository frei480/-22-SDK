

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) Error - Выдать сообщение об ошибке | Scroll [ [ [ ](errorw.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](drawslide.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](message_error_pause_yesno_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksError](kompasobject_kserror.md).

Синтаксис:

void Error ( char * s );

Входной параметр:

| s | \- строка с текстом сообщения. |
| --- | --- |
  
Примечание::

1\. После вывода сообщения будет ожидаться нажатие любой клавиши.

2\. При использовании Unicode следует использовать функцию [ErrorW](errorw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |