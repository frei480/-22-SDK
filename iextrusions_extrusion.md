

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IExtrusions ](iextrusions.md) > [IExtrusions - свойства ](iextrusions_props.md) Extrusion - Операция выдавливания, заданная по индексу или ссылке | Scroll [ [ [ ](iextrusions_methods.md "К следующему разделу")](iextrusions_props.md "На уровень выше")](iextrusions_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iextrusions.md)

Тип данных: указатель на интерфейс [IExtrusion](iextrusion.md)

Синтаксис Automation:

| Extrusion = iObject.Extrusion( index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Extrusion = iObject.GetExtrusion( index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Extrusion( index, &Extrusion ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| VARIANT index | \- индекс операции выдавливания. |
| --- | --- |
  
Примечание:

В качестве индекса может использоваться:

•индекс объекта в коллекции,

•ссылка на объект (reference).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |