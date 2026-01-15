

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования компонентов сборки ](nt_copy_asm.md) > [Копия компонентов сборки по кривой (Интерфейсы ksCurvePartArrayDefinition, ICurvePartArrayDefinition) ](kscurvepartarraydefinition.md) > [ksCurvePartArrayDefinition - свойства ](kscurvepartarraydefinition_props.md) factor - Признак полного шага | Scroll [ [ [ ](kscurvepartarraydefinition_fullcurve.md "К следующему разделу")](kscurvepartarraydefinition_props.md "На уровень выше")](kscurvepartarraydefinition_count.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurvepartarraydefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- свойство [step](kscurvepartarraydefinition_step.md) устанавливает расстояние между крайними элементами массива вдоль траектории, |
| --- | --- |
| FALSE | \- свойство [step](kscurvepartarraydefinition_step.md) устанавливает расстояние между соседними элементами массива вдоль траектории. |
  
Синтаксис Automation:

| factor = iArrayCurve.factor | Получить свойство([* ](1.md)) |
| --- | --- |
| iArrayCurve.factor = factor | Установить свойство ([* ](1.md)) |
| factor = iArrayCurve.GetFactor() | Получить свойство ([**](2.md)) |
| iArrayCurve.SetFactor(factor) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |