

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции ввода параметров ](enter_params_common.md) ksExecDialSymbolW - Вызов диалога "Вставка символа" (Unicode) | Scroll [ [ [ ](ksexecdialspecialsymbol.md "К следующему разделу")](enter_params_common.md "На уровень выше")](ksexecdialsymbol.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksExecDialSymbol( void *HWindow, int * symb, LPSTR font, unsigned int len );

Входные параметры:

| HWindow | \- дескриптор окна, |
| --- | --- |
| symb | \- номер символа на котором будет стоять курсор, |
| font | \- имя шрифта в диалоге, |
| len | \- размер буфера для имени шрифта. |
  
Выходные параметры:

| symb | \- номер выбранного символа, |
| --- | --- |
| font | \- имя выбранного шрифта. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| -1 | \- в случае неудачи или закрытия диалога по отмене. |
  
См. также функцию [ksGetSnapInfo](ksgetsnapinfo.md) \- Получить текущую информацию о привязках.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |