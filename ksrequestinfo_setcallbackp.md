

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) > [Запрос к системе (Интерфейс ksRequestInfo) ](ksrequestinfo.md) > [RequestInfo - методы ](ksrequestinfo_methods.md) SetCallBackP - Установить имя функции обратной связи для процесса Placement | Scroll [ [ [ ](ksrequestinfo_setcallbackpex.md "К следующему разделу")](ksrequestinfo_methods.md "На уровень выше")](ksrequestinfo_setcallbackcmex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo.md)

Синтаксис Automation:

BOOL SetCallBackP (LPCTSTR methodName,

long hInst,

LPDISPATCH dispatchOCX);

Входные параметры:

| methodName | \- строка с именем функции обратной связи, |
| --- | --- |
| hInst | \- идентификатор приложения (dll), в котором реализована CallBack-функция, |
| dispatchOCX | \- указатель на интерфейc IDispatch, в котором реализована CallBack-функция. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Если разрабатываемое приложение dll, тогда заполняется параметр hInst, а dispatchOCX = NULL.

2\. Если разрабатываемое приложение ActiceX DLL, тогда заполняется параметр dispatchOCX, а hInst = 0.

3\. Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64. Рекомендуется использовать функцию [ksRequestInfo::SetCallBackPEx](ksrequestinfo_setcallbackpex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |