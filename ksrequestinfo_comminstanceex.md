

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) > [Запрос к системе (Интерфейс ksRequestInfo) ](ksrequestinfo.md) > [RequestInfo - свойства ](ksrequestinfo_props.md) commInstanceEx - Идентификатор приложения (dll), в котором размещены ресурсы процесса | Scroll [ [ [ ](ksrequestinfo_commandsstring.md "К следующему разделу")](ksrequestinfo_props.md "На уровень выше")](ksrequestinfo_comminstance.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksrequestinfo.md).

Тип данных: VARIANT.

Синтаксис Automation:

| commInstance = Object.commInstanceEx | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.commInstanceEx = commInstance | Установить свойство ([* ](1.md)) |
| commInstance = Object.GetCommInstanceEx() | Получить свойство ([**](2.md)) |
| Object.SetCommInstanceEx( commInstance ) | Установить свойство ([**](2.md)) |
  
Примечание:

HINSTANCE библиотеки нужно передать через VARIANT, как VT_I4 в Win32 и VT_I8 в x64.

Для правильного формирования _variant_t HINSTANCE нужно передавать через приведение к (LONG_PTR).

В библиотеках, использующих автоматизацию, рекомендуется использовать данное свойство вместо [ksRequestInfo::commInstance](ksrequestinfo_comminstance.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |