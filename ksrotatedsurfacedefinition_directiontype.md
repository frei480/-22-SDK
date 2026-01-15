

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Поверхность вращения (Интерфейсы ksRotatedSurfaceDefinition и IRotatedSurfaceDefinition) ](ksrotatedsurfacedefinition.md) > [ksRotatedSurfaceDefinition - свойства ](ksrotatedsurfacedefinition_props.md) directionType - Направление вращения | Scroll [ [ [ ](ksrotatedsurfacedefinition_toroidshapetype.md "К следующему разделу")](ksrotatedsurfacedefinition_props.md "На уровень выше")](ksrotatedsurfacedefinition_closedshell.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrotatedsurfacedefinition.md)

Тип данных: short

Значения свойства:

|  | [Типы направлений...](direction_type.md) |
| --- | --- |
  
Синтаксис Automation:

| directionType = iRotatedSurface.directionType | Получить свойство ([* ](1.md)) |
| --- | --- |
| iRotatedSurface.directionType = directionType | Установить свойство([* ](1.md)) |
| directionType = iRotatedSurface.GetDirectionType() | Получить свойство ([**](2.md)) |
| iRotatedSurface.SetDirectionType (directionType) | Установить свойство ([**](2.md)) |
  
Примечание:

1\. Прямое направление - вдоль нормали к плоскости эскиза и всегда против часовой стрелки.

2\. Нормаль, проведенная к поверхности тела, всегда выходит из тела.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |