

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksSetProgressTextW - Установить текст в строке состояния индикатора прогресса (Unicode) | Scroll [ [ [ ](ksstartprogressbar.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](kssetprogresstext.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation – [IProgressBarIndicator::SetText](iprogressbarindicator_settext.md).

Синтаксис:

void LIB_FUNC ksSetProgressTextW (LPWSTR newText);

Входные параметры:

| newText | \- текст в строке состояния. |
| --- | --- |
  
Примечание:

1\. Метод выполняется как при запущенном индикаторе прогресса командой [ksStartProgressBar](ksstartprogressbar.md), так и при остановленном.

2\. Если команда выполняется при запущенном индикаторе прогресса, устанавливаемый текст запоминается как последний текст перед запуском индикатора, и после остановки индикатора командой [ksStopProgressBar](ksstopprogressbar.md) в строке состояния будет отображаться текст newText.

3\. При использовании ANSI следует использовать функцию [ksSetProgressText](kssetprogresstext.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |