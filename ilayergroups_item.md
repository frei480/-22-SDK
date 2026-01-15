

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroups ](ilayergroups.md) > [ILayerGroups - свойства ](ilayergroups_props.md) Item - Группа, заданная по индексу, имени или уникальному идентификатору | Scroll [ [ [ ](ilayergroups_methods.md "К следующему разделу")](ilayergroups_props.md "На уровень выше")](ilayergroups_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroups.md)

Тип данных: указатель на интерфейс [ILayerGroup](ilayergroup.md)

Синтаксис Automation:

| Item = iObject.Item | Получить свойство ([* ](1.md)) |
| --- | --- |
| Item = iObject.GetItem() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Item (&Item) | Получить свойство |
| --- | --- |
  
Входные параметры:

| index | \- индекс объекта в коллекции (тип VARIANT). |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

В качестве индекса может использоваться индекс элемента в массиве, имя или уникальный идентификатор [ILayerGroup::UniqueId](ilayergroup_uniqueid.md). Для получения группы по идентификатору нужно передать вещественное число, установив тип значения VT_R8.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |