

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования компонентов сборки ](nt_copy_asm.md) > [Копия компонентов сборки по параллельной сетке (Интерфейсы ksMeshPartArrayDefinition, IMeshPartArrayDefinition) ](ksmeshpartarraydefinition.md) > [ksMeshPartArrayDefinition - свойства ](ksmeshpartarraydefinition_props.md) factor2 - Признак полного шага копирования вдоль второй оси | Scroll [ [ [ ](ksmeshpartarraydefinition_insideflag.md "К следующему разделу")](ksmeshpartarraydefinition_props.md "На уровень выше")](ksmeshpartarraydefinition_factor1.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmeshpartarraydefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- свойство [step2](ksmeshpartarraydefinition_step2.md) устанавливает расстояние между крайними элементами вдоль второй оси, |
| --- | --- |
| FALSE | \- свойство step2 устанавливает расстояние между соседними элементами вдоль второй оси. |
  
Синтаксис Automation:

| factor2 = iMeshArray.factor2 | Получить свойство([* ](1.md)) |
| --- | --- |
| iMeshArray.factor2 = factor2 | Установить свойство ([* ](1.md)) |
| factor2 = iMeshArray.GetFactor2() | Получить свойство ([**](2.md)) |
| iMeshArray.SetFactor2(factor2) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |