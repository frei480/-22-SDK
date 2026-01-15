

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) Performance - Объект является исполнением | Scroll [ [ [ ](ispecificationbaseobject_spcused.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_isgroupobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: BOOL

Синтаксис Automation:

| Performance = iObject.Performance | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Performance = Performance | Установить свойство ([* ](1.md)) |
| Performance = iObject.GetPerformance() | Получить свойство ([**](2.md)) |
| iObject.SetPerformance( Performance ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Performance( &Performance ) | Получить свойство |
| --- | --- |
| iObject->put_Performance( Performance ) | Установить свойство |
  
Значения свойства:

| TRUE | \- Объект является исполнением, |
| --- | --- |
| FALSE | \- Объект не является исполнением. |
  
Примечание:

Объекты спецификации, являющиеся исполнением, отличаются от простого объекта наличием суффикса исполнения. Их обозначение должно заканчиваться суффиксом с номером исполнения. Например: -02, -03, -10.

Отображение объектов, являющимися исполнениями зависит от настроек стиля спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |