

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции ввода параметров ](enter_params_common.md) ksExecDialPredefinedTextW - Получить предопределенный текст из файла текстовых шаблонов (Unicode) | Scroll [ [ [ ](ksexecdialpredefinedtextex.md "К следующему разделу")](enter_params_common.md "На уровень выше")](ksexecdialpredefinedtext.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksExecDialPredefinedText](kompasobject_ksexecdialpredefinedtext.md).

Синтаксис:

int LIB_FUNC ksExecDialPredefinedTextW (void *HWindow, LPWSTR str, int sizeStr);

Входные параметры:

| HWindow | \- несущее окно, |
| --- | --- |
| sizeStr | \- размер строки str. |
  
Выходной параметр:

| str | \- строка-буфер, в которую будет помещен текст. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Все строки складываются в одну строку str с переводом строки "\n".

2\. При использовании ANSI следует использовать функцию [ksExecDialPredefinedText](ksexecdialpredefinedtext.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |