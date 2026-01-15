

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IMultiline ](imultiline.md) > [IMultiline - свойства ](imultiline_props.md) TrackingType - Тип обхода вершины | Scroll [ [ [ ](imultiline_vertexcount.md "К следующему разделу")](imultiline_props.md "На уровень выше")](imultiline_linestyle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultiline.md)

Тип данных: из перечисления [ksMlVertexTrackingEnum](ksmlvertextrackingenum.md)

Синтаксис Automation:

| TrackingType = iObject.TrackingType( LineIndex ); | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.TrackingType( LineIndex ) = TrackingType; | Установить свойство ([* ](1.md)) |
| TrackingType = iObject.GetTrackingType( LineIndex ); | Получить свойство ([**](2.md)) |
| iObject.SetTrackingType( LineIndex, TrackingType ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TrackingType( LineIndex, &TrackingType ) | Получить свойство |
| --- | --- |
| iObject->put_TrackingType( LineIndex, TrackingType ) | Установить свойство |
  
Входные параметры:

| long LineIndex | \- индекс линии. |
| --- | --- |
  
Примечание:

Свойство позволяет устанавливать и получать тип обхода вершины мультилинии.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |