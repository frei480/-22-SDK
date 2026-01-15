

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IContour ](icontour.md) > [IContour - свойства ](icontour_props.md) Segment - Получить сегмент | Scroll [ [ [ ](icontour_tmpobjects.md "К следующему разделу")](icontour_props.md "На уровень выше")](icontour_count.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontour.md)

Тип данных: указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| Segment = iObject.Segment(Index); | Получить свойство([* ](1.md)) |
| --- | --- |
| Segment = iObject.GetSegment(Index); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Segment(Index, &Segment ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить интерфейс сегмента контура [IContourSegment](icontoursegment.md).

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |