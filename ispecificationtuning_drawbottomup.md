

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) DrawBottomUp - Строить снизу вверх | Scroll [ [ [ ](ispecificationtuning_initialposition.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_disablenestingblockemptystrings.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| DrawBottomUp = iObject.DrawBottomUp | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DrawBottomUp = DrawBottomUp | Установить свойство ([* ](1.md)) |
| DrawBottomUp = iObject.GetDrawBottomUp() | Получить свойство ([**](2.md)) |
| iObject.SetDrawBottomUp (DrawBottomUp) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawBottomUp (&DrawBottomUp) | Получить свойство |
| --- | --- |
| iObject->put_DrawBottomUp (DrawBottomUp) | Установить свойство |
  
Значения свойства:

| TRUE | \- строить снизу вверх, |
| --- | --- |
| FALSE | \- строить сверху вниз. |
  
Примечание:

Позволяет управлять порядком следования разделов и объектов в них. Если значение свойства - TRUE, разделы располагаются в порядке, обратном указанному в стиле спецификации, и порядок сортировки объектов также становится «обратным». Такой порядок расположения предписывается некоторыми СТП при заполнении спецификации, размещаемой на чертеже.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |