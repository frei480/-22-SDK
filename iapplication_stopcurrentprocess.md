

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс IApplication ](iapplication.md) > [IApplication - методы ](iapplication_methods.md) StopCurrentProcess - Остановить текущий процесс в документе | Scroll [ [ [ ](iapplication_events.md "К следующему разделу")](iapplication_methods.md "На уровень выше")](iapplication_quit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplication.md)

Синтаксис Automation:

void StopCurrentProcess (BOOL postMessage, LPDISPATCH pDoc);

Синтаксис COM:

HRESULT StopCurrentProcess([in, defaultvalue(FALSE)]VARIANT_BOOL postMessage, [in, defaultvalue(0)] IKompasDocument* pDoc);

Входные параметры:

| postMessage | \- способ остановки процесса, |
| --- | --- |
| pDoc | \- указатель на интерфейс [IKompasDocument](ikompasdocument.md), в котором требуется остановить процесс. |
  
Примечание:

1\. Если процесс требуется остановить немедленно, то параметр postMessage должен иметь значение FALSE, однако такая остановка не всегда возможна, например, остановка из обработчика события. В этом случае результат обработки события должен быть обработан процессом; процессу надо сообщить, чтобы он остановился после обработки события. Для этого параметру postMessage нужно установить значение TRUE.

2\. Если параметру pDoc установлено значение 0, то процесс будет остановлен в текущем документе.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |