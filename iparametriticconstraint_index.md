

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - свойства ](iparametriticconstraint_props.md) Index - Индекс точки на объекте (начинается с 0, у дуги и окружности 0-центр) | Scroll [ [ [ ](iparametriticconstraint_minutes.md "К следующему разделу")](iparametriticconstraint_props.md "На уровень выше")](iparametriticconstraint_expression.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Тип данных: long

Синтаксис Automation:

| Index = iObject.Index | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Index = Index | Установить свойство ([* ](1.md)) |
| Index = iObject.GetIndex() | Получить свойство ([**](2.md)) |
| iObject.SetIndex(Index) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Index = iObject->get_Index() | Получить свойство |
| --- | --- |
| iObject->put_Index(Index) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить индекс точки на данном графическом объекте. Применяется, например, для ограничения "Совпадение двух точек"(ksCMergePoints).

2\. Изменение параметра возможно на этапе создания ограничения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |