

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы пространственных кривых ](int_pr_curve.md) > [Цилиндрическая спираль (Интерфейсы ksCylindricSpiralDefinition и CylindricSpiralDefinition ](kscylindricspiraldefinition.md) > [ICylindricSpiralDefinition - свойства ](kscylindricspiraldefinition_props.md) heightAddHow - Признак дополнительной высоты | Scroll [ [ [ ](kscylindricspiraldefinition_heighttype.md "К следующему разделу")](kscylindricspiraldefinition_props.md "На уровень выше")](kscylindricspiraldefinition_heightadd.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscylindricspiraldefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- продолжить за объект, |
| --- | --- |
| FALSE | \- не доходя до объекта. |
  
Синтаксис Automation:

| heightAddHow = iCylindricSpiral.heightAddHow | Получить свойство ([* ](1.md)) |
| --- | --- |
| iCylindricSpiral.heightAddHow = heightAddHow | Установить свойство ([* ](1.md)) |
| heightAddHow = iCylindricSpiral.GetHeightAddHow() | Получить свойство ([**](2.md)) |
| iCylindricSpiral.SetHeightAddHow(heightAddHow) | Установить свойство ([**](2.md)) |
  
Примечание

Данное свойство используется только при способе задания высоты "по объекту" ([heightType](kscylindricspiraldefinition_heighttype.md) = 1).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |