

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий приложения ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify5.md) > [ksKompasObjectNotify, IKompasObjectNotify - события ](kskompasobjectnotify5_events_.md) BeginRequestFiles - Запрос имен файлов | Scroll [ [ [ ](kskompasobjectnotify5_changeactivedocument.md "К следующему разделу")](kskompasobjectnotify5_events_.md "На уровень выше")](kskompasobjectnotify5_beginopenfile.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL BeginRequestFiles( long requestID, VARIANT * files );

Синтаксис COM:

BOOL BeginRequestFiles( long requestID, VARIANT * files );

Входные параметры:

| requestID | \- тип запроса файлов из перечисления [ksRequestFilesTypeEnum](ksrequestfilestypeenum.md). |
| --- | --- |
  
Выходные параметры:

| files | \- имя файла или список SafeArray файлов. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- использовать стандартный диалог выбора файлов, |
| --- | --- |
| FALSE | \- если список файлов задан - использовать файл или файлы из списка, если список файлов не задан - отмена выбора файлов. |
  
Примечание:

1\. Если выбран один файл, то в VARIANT его имя можно положить как строку, тип VARIANT-а - VT_BSTR. Если выбрано несколько файлов, то их имена в VARIANT нужно положить как массив строк тип VARIANT-а - VT_ARRAY | VT_BSTR.

2\. Возможность множественного выбора и допустимые расширения файлов зависят от типа запроса файлов.

3\. В данных событиях в отличие от других событий начала какого либо действия требуется обработка трех состояний:

•отказ пользователя или обработка события выполнена полностью на стороне библиотеки - событие возвращает FALSE;

•событие возвращает TRUE и имя файла для продолжения выполнения команды - процесс продолжается без запуска диалога выбора файла или файлов;

•событие возвращает TRUE, но имя файла не возвращается - запускается стандартный диалог выбора файла из системы КОМПАС.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |