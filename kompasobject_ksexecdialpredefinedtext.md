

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksExecDialPredefinedText - Получить предопределенный текст из файла текстовых шаблонов (с расширением tdp) | Scroll [ [ [ ](kompasobject_ksexecdialpredefinedtextex.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksedittextline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksExecDialPredefinedText](ksexecdialpredefinedtext.md).

Синтаксис Automation:

BSTR ksExecDialPredefinedText (long HWindow, long FAR* res);

Входной параметр:

| Hwindow | \- несущее окно. |
| --- | --- |
  
Выходной параметр:

| res | \- результат работы функции: 1 - в случае успеха, 0 - в случае неудачи. |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс [ksDynamicArray](ksdynamicarray.md) массива строк, тип массива - TEXT_LINE_ARR. | \- в случае успеха, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

Метод возвращает все строки. Они складываются в одну с переводом строки "\n"

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |