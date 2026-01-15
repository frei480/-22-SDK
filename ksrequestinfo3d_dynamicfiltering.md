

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - свойства ](ksrequestinfo3d_props.md) DynamicFiltering - Режим динамической фильтрации | Scroll [ [ [ ](ksrequestinfo3d_menuid.md "К следующему разделу")](ksrequestinfo3d_props.md "На уровень выше")](ksrequestinfo3d_cursorname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Аналог данного свойства при использовании COM - методы [IRequestInfo::GetDynamicFiltering](irequestinfo_getdynamicfiltering.md) и[ IRequestInfo::SetDynamicFiltering](irequestinfo_setdynamicfiltering.md).

Тип данных: BOOL

Значения свойства:

| TRUE | \- режим динамической фильтрации включен. |
| --- | --- |
  
Синтаксис Automation:

| DynamicFiltering = iObject.DynamicFiltering | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DynamicFiltering = DynamicFiltering | Установить свойство ([* ](1.md)) |
| DynamicFiltering = iObject.GetDynamicFiltering() | Получить свойство ([**](2.md)) |
| iObject.SetDynamicFiltering (DynamicFiltering) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| DynamicFiltering = iObject.GetDynamicFiltering() | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SetDynamicFiltering (DynamicFiltering) | Получить свойство ([**](2.md)) |
  
Примечания:

Свойство распространяется на работу процесса указания местоположения или объектов [ksDocument3D::UserGetPlacementAndEntity](ksdocument3d_usergetplacementandentity.md).

Перед запуском процесса определяются параметры запроса к системе - интерфейс ksRequestInfo3D, в котором можно определить функцию фильтрации.

Если свойство DynamicFiltering, определяющее режим динамической фильтрации, равно FALSE (умолчательный режим), то функция фильтрации вызывается только когда курсор проходит над объектом, чтобы библиотека могла сообщить системе подходит данный объект или нет. Если функция фильтрации возвращает TRUE, объект библиотеке подходит.

Если свойство DynamicFiltering равно TRUE, то функция фильтрации вызывается не только когда курсор проходит над объектом, но и когда объекта под курсором нет. В таком случае передается сигнал библиотеке, что объекта под курсором нет. Возвращаемое значение функции фильтрации игнорируется.

Если свойство включено, то метод фильтрации объектов, заданный функцией [ksRequestInfo3D::SetFilterCallBack](ksrequestinfo3d_setfiltercallback.md), будет вызываться динамически, не зависимо от того установлен курсор над объектом или нет.

Если свойство выключено, то метод будет вызываться, только если курсор находится над объектом.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |