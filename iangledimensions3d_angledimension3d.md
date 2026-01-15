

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) > [Интерфейс IAngleDimensions3D ](iangledimensions3d.md) > [IAngleDimensions3D - свойства ](iangledimensions3d_props.md) AngleDimension3D -Указатель на угловой размер, заданный по индексу | Scroll [ [ [ ](iangledimensions3d_methods.md "К следующему разделу")](iangledimensions3d_props.md "На уровень выше")](iangledimensions3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iangledimensions3d.md)

Тип данных: указатель на интерфейс углового размера [IAngleDimension3D](iangledimension3d.md)

Синтаксис Automation:

| AngleDimension = iObject.AngleDimension3D( Index ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| AngleDimension = iObject.GetAngleDimension3D( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AngleDimension3D( Index, &AngleDimension ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс размера в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс размера. |
| --- | --- |
  
Примечание:

1\. В качестве индекса может использоваться индекс в коллекции и reference объекта.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |