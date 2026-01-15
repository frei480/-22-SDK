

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - свойства ](iparametriticconstraint_props.md) PartnerIndex - Индекс точки на втором объекте (начинается с 0, у дуги и окружности 0-центр) | Scroll [ [ [ ](iparametriticconstraint_partnersegmentindex.md "К следующему разделу")](iparametriticconstraint_props.md "На уровень выше")](iparametriticconstraint_partner.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Тип данных: long

Синтаксис Automation:

| PartnerIndex = iObject.PartnerIndex | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.PartnerIndex = PartnerIndex | Установить свойство ([* ](1.md)) |
| PartnerIndex = iObject.GetPartnerIndex() | Получить свойство ([**](2.md)) |
| iObject.SetPartnerIndex(PartnerIndex) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| PartnerIndex = iObject->get_PartnerIndex() | Получить свойство |
| --- | --- |
| iObject->put_PartnerIndex(PartnerIndex) | Установить свойство |
  
Значения свойства:

| TRUE | \- описание активно, |
| --- | --- |
| FALSE | \- описание неактивно. |
  
Примечание:

Свойство позволяет установить и получить индекс точки на втором графическом объекте, который используется для создания ограничения.

Применяется, например, для ограничения "Совпадение двух точек"(ksCMergePoints).

Изменение параметра возможно на этапе создания ограничения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |