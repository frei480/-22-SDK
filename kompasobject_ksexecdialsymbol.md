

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksExecDialSymbol - Вызов диалога Вставка символа | Scroll [ [ [ ](kompasobject_ksexecdialspecialsymbol.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksexecdialpredefinedtextex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций -[ ksExecDialSymbol](ksexecdialsymbol.md).

Синтаксис Automation:

BSTR ksExecDialSymbol( long HWindow, long * symb, BSTR font );

Входные параметры:

| HWindow | \- дескриптор окна, |
| --- | --- |
| symb | \- номер символа, на котором будет стоять курсор, |
| font | \- имя шрифта в диалоге. |
  
Выходные параметры:

| symb | \- номер выбранного символа. |
| --- | --- |
  
Возвращаемое значение:

| Имя шрифта | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае неудачи или закрытии диалога по отмене. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |