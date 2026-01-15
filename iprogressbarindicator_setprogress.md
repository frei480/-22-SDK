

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProgressBarIndicator ](iprogressbarindicator.md) > [IProgressBarIndicator - методы ](iprogressbarindicator_methods.md) SetProgress - Установить текущее значение индикатора | Scroll [ [ [ ](iprogressbarindicator_settext.md "К следующему разделу")](iprogressbarindicator_methods.md "На уровень выше")](iprogressbarindicator_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprogressbarindicator.md)

Аналог данного метода при использовании API экспортных функций - [ksSetProgressBar](kssetprogressbar.md)

Синтаксис Automation:

void SetProgress (long currentVal, LPCTSTR newText, BOOL resetText);

Синтаксис COM:

HRESULT SetProgress (long currentVal, BSTR newText, VARIANT_BOOL resetText);

Входные параметры:

| currentVal | \- текущее значение значение индикатора, |
| --- | --- |
| newText | \- текст в строке состояния, |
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