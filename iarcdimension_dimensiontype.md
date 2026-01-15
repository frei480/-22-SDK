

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IArcDimension ](iarcdimension.md) > [IArcDimension - свойства ](iarcdimension_props.md) DimensionType - Тип размера (Выносные линии от центра\Параллельные выносные линии) | Scroll [ [ [ ](iarcdimension_direction.md "К следующему разделу")](iarcdimension_props.md "На уровень выше")](iarcdimension_baseobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iarcdimension.md)

Тип данных: BOOL

Значения свойства:

| true | \- выносные линии от центра; |
| --- | --- |
| false | \- параллельные выносные линии. |
  
Синтаксис Automation:

| DimensionType = Object.DimensionType | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.DimensionType = DimensionType | Установить свойство ([* ](1.md)) |
| DimensionType = Object.GetDimensionType() | Получить свойство ([**](2.md)) |
| Object.SetDimensionType( DimensionType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DimensionType( &DimensionType ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_DimensionType( DimensionType ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Свойство позволяет задать направление выносных линий – от центра или параллельные выносные линии, проведенному в середину дуги. Если угол раствора дуги больше 180 градусов, возможно создание размера только с выносными линиями от центра.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |