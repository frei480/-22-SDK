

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) Интерфейс IProgressBarIndicator | Scroll [ [ [ ](iprogressbarindicator_methods.md "К следующему разделу")](ap1803662.md "На уровень выше")](iprocess3d_runtakecreateobjectprocess.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс индикатора прогресса.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IProgressBarIndicator](iprogressbarindicator.md)

Описание:

Позволяет запускать, устанавливать текущее значение, останавливать индикатор прогресса, устанавливать текст в строке состояния.

Примечание:

1\. Данный интерфейс можно получить от интерфейса IApplication с помощью метода [IApplication::ProgressBarIndicator](iapplication_progressbarindicator.md).

2\. Для работы с индикатором прогресса необходимо, получив указатель на интерфейс индикатора, запустить его командой [IProgressBarIndicator::Start](iprogressbarindicator_start.md). Текущие значения и текст устанавливать командой [IProgressBarIndicator::SetProgress](iprogressbarindicator_setprogress.md). По завершении отображаемого процесса завершить работу с индикатором командой [IProgressBarIndicator::Stop](iprogressbarindicator_stop.md). Для отображения следующего процесса необходимо повторно запустить индикатор (при необходимости с новыми параметрами) от ранее полученного указателя на интерфейс.

3\. Команда [IProgressBarIndicator::SetText](iprogressbarindicator_settext.md) выполняется независимо от того, запущен индикатор прогресса или нет.

4\. Если получены несколько указателей на интерфейс [IProgressBarIndicator](iprogressbarindicator.md), и по одному из указателей индикатор запущен командой [IProgressBarIndicator::Start](iprogressbarindicator_start.md), по любому другому указателю может быть выполнена команда [IProgressBarIndicator::SetProgress](iprogressbarindicator_setprogress.md) или [IProgressBarIndicator::Stop](iprogressbarindicator_stop.md). Команда [IProgressBarIndicator::Start](iprogressbarindicator_start.md) повторно не выполняется до остановки индикатора.

Подразделы:

[IProgressBarIndicator - методы ](iprogressbarindicator_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |