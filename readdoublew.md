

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции ввода параметров ](enter_params_common.md) ReadDoubleW - Ввести вещественное число с контролем попадания значения в заданный интервал (Unicode) | Scroll [ [ [ ](readint.md "К следующему разделу")](enter_params_common.md "На уровень выше")](readdouble.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksReadDouble](kompasobject_ksreaddouble.md).

Синтаксис:

int LIB_FUNC ReadDoubleW (LPWSTR smess, double def, double min, double max, double *value);

Входные параметры:

| smess | \- строка приглашения, |
| --- | --- |
| def | \- значение, предлагаемое по умолчанию, |
| min,max | \- интервал возможных значений, |
| value | \- результат ввода. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании ANSI следует использовать функцию [ReadDouble](readdouble.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |