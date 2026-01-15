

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProgressBarIndicator ](iprogressbarindicator.md) > [IProgressBarIndicator - методы ](iprogressbarindicator_methods.md) SetText - Установить текст в строке состояния индикатора | Scroll [ [ [ ](iprogressbarindicator_start.md "К следующему разделу")](iprogressbarindicator_methods.md "На уровень выше")](iprogressbarindicator_setprogress.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprogressbarindicator.md)

Аналог данного метода при использовании API экспортных функций - [ksSetProgressText](kssetprogresstext.md).

Синтаксис Automation:

void SetText (LPCTSTR newText);

Синтаксис COM:

HRESULT SetText (BSTR newText);

Входные параметры:

| newText | \- текст в строке состояния, |
| --- | --- |
  
Примечание:

1\. Метод выполняется как при запущенном индикаторе прогресса командой [IProgressBarIndicator::Start](iprogressbarindicator_start.md), так и при остановленном.

2\. Если команда выполняется при запущенном индикаторе прогресса, устанавливаемый текст запоминается как последний текст перед запуском индикатора, и после остановки индикатора командой [IProgressBarIndicator::Stop](iprogressbarindicator_stop.md) в строке состояния будет отображаться текст newText.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |