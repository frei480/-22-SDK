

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProgressBarIndicator ](iprogressbarindicator.md) > [IProgressBarIndicator - методы ](iprogressbarindicator_methods.md) Stop - Остановить индикатор прогресса | Scroll [ [ [ ](iprocessinfowindow.md "К следующему разделу")](iprogressbarindicator_methods.md "На уровень выше")](iprogressbarindicator_start.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprogressbarindicator.md)

Аналог данного метода при использовании API экспортных функций - [ksStopProgressBar](ksstopprogressbar.md).

Синтаксис Automation:

void Stop (LPCTSTR newText, BOOL resetTxt);

Синтаксис COM:

HRESULT Stop (BSTR newText, VARIANT_BOOL resetTxt);

Входные параметры:

| newText | \- текст в строке состояния, |
| --- | --- |
| resetText | \- TRUE - обновить текст в строке состояния. |
  
Примечание:

Метод выполняется, если индикатор прогресса запущен командой [IProgressBarIndicator::Start](iprogressbarindicator_start.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |