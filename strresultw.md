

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) StrResultW - Вывести строку, соответствующую результату работы библиотеки (Unicode ) | Scroll [ [ [ ](writeslide.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](strresult.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksStrResult](kompasobject_ksstrresult.md).

Синтаксис:

void LIB_FUNC StrResultW (LPWSTR str, int limit );

Входной параметр:

| limit | \- ограничение по длине строки. |
| --- | --- |
  
Возвращаемое значение:

| str | \- строка сообщения, соответствующая результату работы библиотеки. |
| --- | --- |
  
Примечание:

1\. Функция сбрасывает флаг ошибки в случае, если она не является фатальной.

2\. При использовании ANSI следует использовать функцию [StrResult](strresult.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |