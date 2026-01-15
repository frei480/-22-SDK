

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Средняя плоскость (Интерфейсы ksPlaneMiddleDefinition, IPlaneMiddleDefinition) ](ksplanemiddledefinition.md) > [IPlaneMiddleDefinition - свойства ](ksplanemiddledefinition_props.md) position - Положение плоскости | Scroll [ [ [ ](ksplanemiddledefinition_methods.md "К следующему разделу")](ksplanemiddledefinition_props.md "На уровень выше")](ksplanemiddledefinition_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplanemiddledefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- положение 1: позволяет построить биссекторную плоскость, |
| --- | --- |
| FALSE | \- положение 2: позволяет построить плоскость, перпендикулярную биссекторной и проходящую через прямую или точку пересечения опорных объектов. |
  
Синтаксис Automation:

| position = iDocument3D.position | Получить свойство([* ](1.md)) |
| --- | --- |
| iDocument3D.position = position | Установить свойство ([* ](1.md)) |
| position = iDocument3D.GetPosition() | Получить свойство ([**](2.md)) |
| iDocument3D.SetPosition (position) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |