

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksSetProgressBarW - Установить текущее значение индикатора прогресса (Unicode) | Scroll [ [ [ ](kssetprogresstext.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](kssetprogressbar.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation – [IProgressBarIndicator::SetProgress](iprogressbarindicator_setprogress.md).

Синтаксис:

void LIB_FUNC ksSetProgressBarW (long currentVal, LPWSTR newText, int resetText);

Входные параметры:

| currentVal | \- текущее значение значение индикатора, |
| --- | --- |
| newText | \- текст в строке состояния, |
| resetText | 1 - обновить текст в строке состояния, 0 - не обновлять. |
  
Примечание:

1\. Метод выполняется, если индикатор прогресса запущен командой [ksStartProgressBarW](ksstartprogressbarw.md).

2\. При использовании ANSI следует использовать функцию [ksSetProgressBar](kssetprogressbar.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |