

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - методы ](ksrequestinfo3d_methods.md) SetProcessParam - Установить указатель на интерфейс параметров процесса | Scroll [ [ [ ](irequestinfo_setprompt.md "К следующему разделу")](ksrequestinfo3d_methods.md "На уровень выше")](ksrequestinfo3d_setprocessinggroupobjectscallback.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

[Аналог данного метода при использовании Automation - свойство ](ksrequestinfo3d_processparam.md)[ksRequestInfo3D::processParam](ksrequestinfo3d_processparam.md).

Синтаксис COM:

BOOL SetProcessParam( LPUNKNOWN param);

Входные параметры:

| param | \- указатель на интерфейс [IProcessParam](iprocessparam.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

Если в интерфейсе параметров запроса к системе указатель на интерфейс параметров процесса не NULL, то при выполнении процесса UserGetPlacementAndEntity элементы управления из IProcessParam попадут на Панель свойств процесса.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |