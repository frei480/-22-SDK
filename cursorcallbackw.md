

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) CursorCallBackW - Прототип функции обратной связи для запроса точки (Unicode) | Scroll [ [ [ ](drawbitmap.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](cursorcallback.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

typedef int ( WINAPI *CursorCallBackW )( int com,

double * x,

double * y,

RequestInfoW * info,

void *phantom,

int dynamic );

Входные параметры:

| com | \- идентификатор команды из окна команд, |
| --- | --- |
| x, y | \- координаты точки привязки, |
| info | \- указатель на область памяти для замены состава команд, |
| phantom | \- указатель на фантомную группу, |
| dynamic | \- признак динамического вызова. |
  
Возвращаемое значение:

| 1 | \- если нужно продолжить запрос, |
| --- | --- |
| 0 | \- если нужно прекратить запрос. |
  
Примечание.

При использовании ANSI следует использовать функцию [CursorCallBack](cursorcallback.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |