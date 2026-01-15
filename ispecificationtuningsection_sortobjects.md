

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuningSection ](ispecificationtuningsection.md) > [ISpecificationTuningSection - свойства ](ispecificationtuningsection_props.md) SortObjects - Сортировать объекты | Scroll [ [ [ ](ispecificationtuningsection_subsectionon.md "К следующему разделу")](ispecificationtuningsection_props.md "На уровень выше")](ispecificationtuningsection_showdocumentcode.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuningsection.md)

Тип данных: BOOL

Синтаксис Automation:

| SortObjects = iObject.SortObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SortObjects = SortObjects | Установить свойство ([* ](1.md)) |
| SortObjects = iObject.GetSortObjects() | Получить свойство ([**](2.md)) |
| iObject.SetSortObjects (SortObjects) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SortObjects (&SortObjects) | Получить свойство |
| --- | --- |
| iObject->put_SortObjects (SortObjects) | Установить свойство |
  
Значения свойства:

| TRUE | \- сортировка объектов внутри раздела производится по предусмотренным стандартом правилам, |
| --- | --- |
| FALSE | \- в разделе сортировка объектов не производится. |
  
Примечание:

Позволяет включать и отключать автоматическую сортировку объектов в разделе. Если сортировка выключена, объекты будут добавляться в конец раздела и их можно будет перемещать вверх или вниз.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |