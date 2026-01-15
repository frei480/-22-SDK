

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) ksConvertLangStrExW - Конвертировать строку с идентификатором в соответствии с текущим словарем (Unicode) | Scroll [ [ [ ](ksconvertlangwindow.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](ksconvertlangstrex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksConvertLangStrEx](kompasobject_ksconvertlangstrex.md).

Синтаксис:

int LIB_FUNC ksConvertLangStrEx (HINSTANCE hInstance,

unsigned int strID,

LPWSTR dst,

int dstMaxLen );

Входные параметры:

| hInstance | \- HINSTANCE модуля, в котором находится переводимая строка, |
| --- | --- |
| strID | \- идентификатор строки, |
| dst | \- результат - переведенная строка, |
| dstMaxLen | \- максимально допустимая длина строки. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании ANSI следует использовать функцию [ksConvertLangStrEx](ksconvertlangstrex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |