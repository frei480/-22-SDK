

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) > [Интерфейс IRadialDimensions3D ](iradialdimensions3d.md) > [IRadialDimensions3D - свойства ](iradialdimensions3d_props.md) RadialDimension3D - Указатель на радиальный размер, заданный по индексу | Scroll [ [ [ ](iradialdimensions3d_methods.md "К следующему разделу")](iradialdimensions3d_props.md "На уровень выше")](iradialdimensions3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iradialdimensions3d.md)

Тип данных: указатель на интерфейс радиального размера [IRadialDimension3D](iradialdimension3d.md)

Синтаксис Automation:

| RadialDimension = iObject.RadialDimension3D( Index ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| RadialDimension = iObject.GetRadialDimension3D( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_RadialDimension3D( Index, &RadialDimension ) | Получить свойство |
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