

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования компонентов сборки ](nt_copy_asm.md) > [Копия компонентов сборки по кривой (Интерфейсы ksCurvePartArrayDefinition, ICurvePartArrayDefinition) ](kscurvepartarraydefinition.md) > [ksCurvePartArrayDefinition - свойства ](kscurvepartarraydefinition_props.md) fullCurve - Признак расположения копий вдоль всей траектории | Scroll [ [ [ ](kscurvepartarraydefinition_keepangle.md "К следующему разделу")](kscurvepartarraydefinition_props.md "На уровень выше")](kscurvepartarraydefinition_factor.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurvepartarraydefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- первый и последний элементы массива располагаются соответственно в начальной и конечной точках траектории. Свойства [step](kscurvepartarraydefinition_step.md) и [factor](kscurvepartarraydefinition_factor.md) определяются автоматически с учетом условия [count](kscurvepartarraydefinition_count.md). |
| --- | --- |
| FALSE | \- элементы массива располагаются вдоль траектории в соответствии со свойствами step, factor и count. |
  
Синтаксис Automation:

| fullCurve = iArrayCurve.fullCurve | Получить свойство([* ](1.md)) |
| --- | --- |
| iArrayCurve.fullCurve = fullCurve | Установить свойство ([* ](1.md)) |
| fullCurve = iArrayCurve.GetFullCurve() | Получить свойство ([**](2.md)) |
| iArrayCurve.SetFullCurve(fullCurve) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |