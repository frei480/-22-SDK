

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы формообразующих операций ](int_operation.md) > [Основание — элемент выдавливания (Интерфейс ksBaseExtrusionDefinition, IBaseExtrusionDefinition) ](ksbaseextrusiondefinition.md) > [ksBaseExtrusionDefinition - свойства ](ksbaseextrusiondefinition_props.md) directionType - Направление выдавливания | Scroll [ [ [ ](ksbaseextrusiondefinition_methods.md "К следующему разделу")](ksbaseextrusiondefinition_props.md "На уровень выше")](ksbaseextrusiondefinition_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksbaseextrusiondefinition.md)

Тип данных:short.

Синтаксис Automation:

| directionType = iBaseExtrusion.directionType | Получить свойство([* ](1.md)) |
| --- | --- |
| iBaseExtrusion.directionType= directionType | Установить свойство ([* ](1.md)) |
| directionType = iBaseExtrusion.GetDirectionType() | Получить свойство ([**](2.md)) |
| iBaseExtrusion.SetDirectionType(directionType) | Установить свойство ([**](2.md)) |
  
Значения свойства:

|  | [Типы направлений...](direction_type.md) |
| --- | --- |
  
Примечание:

1\. Нормаль, проведенная к грани, всегда направлена наружу ("из тела детали").

2\. Прямое направление совпадает с нормалью, проведенной к плоскости эскиза.

3\. Для вырезаемого элемента выдавливания направление противоположно нормали.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |