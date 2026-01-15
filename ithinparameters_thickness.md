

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IThinParameters ](ithinparameters.md) > [IThinParameters - свойства ](ithinparameters_props.md) Thickness - Толщина стенки | Scroll [ [ [ ](ithinparameters_methods.md "К следующему разделу")](ithinparameters_props.md "На уровень выше")](ithinparameters_thintype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ithinparameters.md)

Тип данных: double

Синтаксис Automation:

| Thickness = iObject.Thickness( normal ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Thickness( normal ) = Thickness; | Установить свойство ([* ](1.md)) |
| Thickness = iObject.GetThickness( normal ); | Получить свойство ([**](2.md)) |
| iObject.SetThickness( normal, Thickness ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Thickness( normal, &Thickness ); | Получить свойство |
| --- | --- |
| iObject->put_Thickness( normal, Thickness ); | Установить свойство |
  
Входные параметры:

| normal | \- TRUE - толщина стенки в направлении наружу, \- FALSE - толщина стенки в направлении внутрь. |
| --- | --- |
  
Примечание.

Позволяет установить и получить толщину стенки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |