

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) > [Запрос к системе (Интерфейс ksRequestInfo) ](ksrequestinfo.md) > [RequestInfo - свойства ](ksrequestinfo_props.md) commandsString - Cтрока меню состава команд | Scroll [ [ [ ](ksrequestinfo_cursor.md "К следующему разделу")](ksrequestinfo_props.md "На уровень выше")](ksrequestinfo_comminstanceex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksrequestinfo.md).

Тип данных:строка.

Синтаксис Automation:

| commandsString = iRequestInfo.commandsString | Получить свойство([* ](1.md)) |
| --- | --- |
| iRequestInfo.commandsString = commandsString | Установить свойство ([* ](1.md)) |
| commandsString = iRequestInfo.GetCommandsString() | Получить свойство ([**](2.md)) |
| iRequestInfo.SetCommandsString (commandsString) | Установить свойство ([**](2.md)) |
  
Примечание:

Это свойство позволяет сформировать одноуровневое меню (без вложенных пунктов).

Восклицательный знак разделяет пункты меню, например, "!Квадрат !Треугольник !Ромб".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |