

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3DParamSurface ](ipoint3dparamsurface.md) > [IPoint3DParamSurface - свойства ](ipoint3dparamsurface_props.md) Offset2 - Величина смещения2 | Scroll [ [ [ ](ipoint3dparamsurface_surfaceobject.md "К следующему разделу")](ipoint3dparamsurface_props.md "На уровень выше")](ipoint3dparamsurface_offset1.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3dparamsurface.md)

Тип данных: double

Синтаксис Automation:

| Offset2 = iObject.Offset2; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Offset2 = Offset2; | Установить свойство ([* ](1.md)) |
| Offset2 = iObject.GetOffset2(); | Получить свойство ([**](2.md)) |
| iObject.SetOffset2( Offset2 ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Offset2( &Offset2 ); | Получить свойство |
| --- | --- |
| iObject->put_Offset2( Offset2 ); | Установить свойство |
  
Примечание:

1\. Для типа смещения по параметру U и V (ksOffsetByUV) - свойство 0..100 (величина V в %).

2\. Для типа смещения по расстояниям от плоских объектов (ksOffsetByLenFromObj) - свойство определяет расстояние от плоского объекта 2.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |