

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IContourSegment ](icontoursegment.md) > [IContourSegment - свойства ](icontoursegment_props.md) > [Интерфейс IContourArc ](icontourarc.md) > [IContourArc - свойства ](icontourarc_props.md) Direction - Направление | Scroll [ [ [ ](icontourarc_radius.md "К следующему разделу")](icontourarc_props.md "На уровень выше")](icontourarc_angle2.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontourarc.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- по часовой стрелке, |
| --- | --- |
| FALSE | \- против часовой стрелки. |
  
Синтаксис Automation:

| Direction = iObject.Direction(); | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Direction() = Direction; | Установить свойство ([* ](1.md)) |
| Direction = iObject.GetDirection(); | Получить свойство ([**](2.md)) |
| iObject.SetDirection( Direction ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Direction( &Direction ) | Получить свойство |
| --- | --- |
| iObject->put_Direction( Direction ) | Установить свойство |
  
Примечание.

Свойство позволяет устанавливать и получать направление дуги.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |