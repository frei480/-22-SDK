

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) > [Запрос к системе (Интерфейс ksRequestInfo) ](ksrequestinfo.md) > [RequestInfo - свойства ](ksrequestinfo_props.md) commInstance - Идентификатор приложения (dll), в котором размещены ресурсы процесса | Scroll [ [ [ ](ksrequestinfo_comminstanceex.md "К следующему разделу")](ksrequestinfo_props.md "На уровень выше")](ksrequestinfo_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo.md)

Тип данных:long.

Синтаксис Automation:

| commInstance = iRequestInfo.commInstance | Получить свойство([* ](1.md)) |
| --- | --- |
| iRequestInfo.commInstance = commInstance | Установить свойство ([* ](1.md)) |
| commInstance = iRequestInfo.GetCommInstance() | Получить свойство ([**](2.md)) |
| iRequestInfo.SetCommInstance (commInstance) | Установить свойство ([**](2.md)) |
  
Примечание:

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64.

Рекомендуется использовать функцию [ksRequestInfo::commInstanceEx](ksrequestinfo_comminstanceex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |