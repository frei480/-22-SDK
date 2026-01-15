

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) > [Запрос к системе (Интерфейс ksRequestInfo) ](ksrequestinfo.md) > [RequestInfo - свойства ](ksrequestinfo_props.md) dynamic - Признак динамического запроса | Scroll [ [ [ ](ksrequestinfo_menuid.md "К следующему разделу")](ksrequestinfo_props.md "На уровень выше")](ksrequestinfo_cursorid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo.md)

Тип данных:long.

Значения признака:

| 0 | \- статический запрос, |
| --- | --- |
| 1 | \- динамический запрос. |
  
Синтаксис Automation:

| dynamic = iRequestInfo.dynamic | Получить свойство([* ](1.md)) |
| --- | --- |
| iRequestInfo.dynamic = dynamic | Установить свойство ([* ](1.md)) |
| dynamic = iRequestInfo.GetDynamic() | Получить свойство ([**](2.md)) |
| iRequestInfo.SetDynamic (dynamic) | Установить свойство ([**](2.md)) |
  
Примечание:

В случае динамического запроса функция обратной связи вызывается по перемещению курсора. В случае статического запроса функция обратной связи вызывается по щелчку мыши.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |