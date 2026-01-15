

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы формообразующих операций ](int_operation.md) > [Элемент выдавливания (Интерфейсы ksExtrusionParam, IExtrusionParam) ](ksextrusionparam.md) > [IExtrusionParam - свойства ](ksextrusionparam_props.md) draftOutwardNormal - Признак уклона внутрь в прямом направлении | Scroll [ [ [ ](ksextrusionparam_draftoutwardreverse.md "К следующему разделу")](ksextrusionparam_props.md "На уровень выше")](ksextrusionparam_direction.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksextrusionparam.md)

Тип данных: BOOL

Значения свойства:

| FALSE | \- уклон наружу, |
| --- | --- |
| TRUE | \- уклон внутрь. |
  
Синтаксис Automation:

| draftOutwardNormal = iExtrusionParam.draftOutwardNormal | Получить свойство([* ](1.md)) |
| --- | --- |
| iExtrusionParam.draftOutwardNormal = draftOutwardNormal | Установить свойство ([* ](1.md)) |
| draftOutwardNormal = iExtrusionParam.GetDraftOutwardNormal() | Получить свойство ([**](2.md)) |
| iExtrusionParam.SetDraftOutwardNormal (draftOutwardNormal) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |