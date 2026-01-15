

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Параметры элемента вращения (Интерфейсы ksRotatedParam, IRotatedParam) ](ksrotatedparam.md) > [IRotatedParam - свойства ](ksrotatedparam_props.md) direction - Направление вращения | Scroll [ [ [ ](ksrotatedparam_toroidshape.md "К следующему разделу")](ksrotatedparam_props.md "На уровень выше")](ksrotatedparam_anglereverse.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksrotatedparam.md)

Тип данных: long

Значения свойства:

|  | [Типы направлений...](direction_type.md) |
| --- | --- |
  
Синтаксис Automation:

| direction = iRotatedParam.direction | Получить свойство([* ](1.md)) |
| --- | --- |
| iRotatedParam.direction = direction | Установить свойство ([* ](1.md)) |
| direction = iRotatedParam.GetDirection() | Получить свойство ([**](2.md)) |
| iRotatedParam.SetDirection(direction) | Установить свойство ([**](2.md)) |
  
Примечание:

Прямое направление - вдоль нормали к плоскости эскиза и всегда против часовой стрелки.

Нормаль, проведенная к поверхности тела, всегда выходит из тела.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |