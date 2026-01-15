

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3DParamSurface ](ipoint3dparamsurface.md) > [IPoint3DParamSurface - свойства ](ipoint3dparamsurface_props.md) Offset1 - Величина смещения1 | Scroll [ [ [ ](ipoint3dparamsurface_offset2.md "К следующему разделу")](ipoint3dparamsurface_props.md "На уровень выше")](ipoint3dparamsurface_offsettype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3dparamsurface.md)

Тип данных: double

Синтаксис Automation:

| Offset1 = iObject.Offset1; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Offset1 = Offset1; | Установить свойство ([* ](1.md)) |
| Offset1 = iObject.GetOffset1(); | Получить свойство ([**](2.md)) |
| iObject.SetOffset1( Offset1 ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Offset1( &Offset1 ); | Получить свойство |
| --- | --- |
| iObject->put_Offset1( Offset1 ); | Установить свойство |
  
Примечание:

1\. Для типа смещения по параметру U и V (ksOffsetByUV) - свойство 0..100 (величина U в %).

2\. Для типа смещения по расстояниям от плоских объектов (ksOffsetByLenFromObj) - свойство определяет расстояние от плоского объекта 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |