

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования компонентов сборки ](nt_copy_asm.md) > [Копия компонентов сборки по параллельной сетке (Интерфейсы ksMeshPartArrayDefinition, IMeshPartArrayDefinition) ](ksmeshpartarraydefinition.md) > [ksMeshPartArrayDefinition - свойства ](ksmeshpartarraydefinition_props.md) factor1 - Признак полного шага копирования вдоль первой оси | Scroll [ [ [ ](ksmeshpartarraydefinition_factor2.md "К следующему разделу")](ksmeshpartarraydefinition_props.md "На уровень выше")](ksmeshpartarraydefinition_count2.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmeshpartarraydefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- свойство [step1](ksmeshpartarraydefinition_count1.md) устанавливает расстояние между крайними элементами вдоль 1-ой оси, |
| --- | --- |
| FALSE | \- свойство step1 устанавливает расстояние между соседними элементами вдоль 1-ой оси. |
  
Синтаксис Automation:

| factor1 = iMeshArray.factor1 | Получить свойство([* ](1.md)) |
| --- | --- |
| iMeshArray.factor1 = factor1 | Установить свойство ([* ](1.md)) |
| factor1 = iMeshArray.GetFactor1() | Получить свойство ([**](2.md)) |
| iMeshArray.SetFactor1(factor1) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |