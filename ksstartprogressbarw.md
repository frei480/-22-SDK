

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksStartProgressBarW - Запустить индикатор прогресса (Unicode) | Scroll [ [ [ ](ksstopprogressbarw.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](ksstartprogressbar.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation – [IProgressBarIndicator::Start](iprogressbarindicator_start.md).

Синтаксис:

void LIB_FUNC ksStartProgressBar (long minVal, long maxVal, LPWSTR newText, int resetText);

Входные параметры:

| minVal | \- минимальное значение шкалы, |
| --- | --- |
| maxVal | \- максимальное значение шкалы, |
| newText | \- текст в строке состояния, |
| resetText | 1 - обновить текст в строке состояния, 0 - не обновлять. |
  
Примечание:

1\. После завершения работы индикатор процесса должен быть остановлен командой [ksStopProgressBar](ksstopprogressbar.md).

2\. При использовании ANSI следует использовать функцию [ksStartProgressBar](ksstartprogressbar.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |