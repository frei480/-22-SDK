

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IMultiline ](imultiline.md) > [IMultiline - свойства ](imultiline_props.md) VertexDirection - Направление дуги в вершине | Scroll [ [ [ ](imultiline_vertexlimiter.md "К следующему разделу")](imultiline_props.md "На уровень выше")](imultiline_vertexcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultiline.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- по часовой стрелке, |
| --- | --- |
| FALSE | \- против часовой стрелки. |
  
Синтаксис Automation:

| VertexDirection = iObject.VertexDirection( VertexIndex ); | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.VertexDirection( VertexIndex ) = VertexDirection; | Установить свойство ([* ](1.md)) |
| VertexDirection = iObject.GetVertexDirection( VertexIndex ); | Получить свойство ([**](2.md)) |
| iObject.SetVertexDirection( VertexIndex, VertexDirection ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_VertexDirection( VertexIndex, &VertexDirection ) | Получить свойство |
| --- | --- |
| iObject->put_VertexDirection( VertexIndex, VertexDirection ) | Установить свойство |
  
Входные параметры:

| long VertexIndex | \- индекс вершины. |
| --- | --- |
  
Примечание:

1\. Свойство позволяет устанавливать и получать направление дуги в вершине мультилинии.

2\. Свойство доступно только при типе обхода вершины ksMTrShear ([ksMlEndLimiterEnum](ksmlendlimiterenum.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |