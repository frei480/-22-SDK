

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) ksConvertLangStrW - Конвертировать строку src в dst в соответствии с текущим словарем (Unicode) | Scroll [ [ [ ](ksconvertlangstrex.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](ksconvertlangstr.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksConvertLangStr](kompasobject_ksconvertlangstr.md).

Синтаксис:

int LIB_FUNC ksConvertLangStr (LPWSTR src, LPWSTR dst, int dstMaxLen);

Входные параметры:

| src | \- строка для конвертирования, |
| --- | --- |
| dstMaxLen | \- максимальная длина переведённой строки. |
  
Выходные параметры:

| dst | \- переведенная строка. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

1\. Функция устарела, предпочтительнее использовать ksConvertLangStrEx

2\. Словарь сохраняется в файле с расширением dic. Строки файла должны иметь следующий формат:

"Вращение"="Rotation"

"Параметры"="Parameters"

...

...

"Перемещение"="Moving"

Строки файла должны быть отсортированы по алфавиту.

3\. При использовании ANSI следует использовать функцию [ksConvertLangStr](ksconvertlangstr.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |