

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMultiTextLeaders ](imultitextleaders.md) > [IMultiTextLeaders - свойства ](imultitextleaders_props.md) MultiTextLeader - Выносная надпись к многослойным конструкциям, заданная по индексу | Scroll [ [ [ ](imultitextleaders_methods.md "К следующему разделу")](imultitextleaders_props.md "На уровень выше")](imultitextleaders_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultitextleaders.md)

Тип данных: указатель на интерфейс [IMultiTextLeader](imultitextleader.md)

Синтаксис Automation:

| MultiTextLeader = iObject.MultiTextLeader(Index) | Получить свойство([* ](1.md)) |
| --- | --- |
| MultiTextLeader = iObject.GetMultiTextLeader(Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_MultiTextLeader(Index, &MultiTextLeader) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, reference объекта. |
| --- | --- |
  
Значения свойства:

| указатель на интерфейс [IMultiTextLeader](imultitextleader.md) | \- в случае успеха, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |