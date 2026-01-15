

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Кинематическая поверхность (Интерфейсы ksEvolutionSurfaceDefinition и IEvolutionSurfaceDefinition) ](ksevolutionsurfacedefinition.md) > [ksEvolutionSurfaceDefinition - свойства ](ksevolutionsurfacedefinition_props.md) sketchShiftType - Тип движения сечения по траектории | Scroll [ [ [ ](ksevolutionsurfacedefinition_methods.md "К следующему разделу")](ksevolutionsurfacedefinition_props.md "На уровень выше")](ksevolutionsurfacedefinition_closedshell.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksevolutionsurfacedefinition.md)

Тип данных: short

Синтаксис Automation:

| sketchShiftType = iEvolution.sketchShiftType | Получить свойство ([* ](1.md)) |
| --- | --- |
| iEvolution.sketchShiftType = sketchShiftType | Установить свойство([* ](1.md)) |
| sketchShiftType = iEvolution.GetSketchShiftType() | Получить свойство ([**](2.md)) |
| iEvolution.SetSketchShiftType(sketchShiftType) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| sketchShiftType = iEvolution.GetSketchShiftType() | Получить свойство |
| --- | --- |
| iEvolution.SetSketchShiftType(sketchShiftType) | Установить свойство |
  
Значения свойства:

| 0 | \- образующая переносится параллельно самой себе, |
| --- | --- |
| 1 | \- образующая при переносе сохраняет исходный угол с направляющей, |
| 2 | \- плоскость образующей выставляется и сохраняется ортогональной направляющей. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |