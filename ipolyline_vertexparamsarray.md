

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IPolyLine ](ipolyline.md) > [IPolyLine - свойства ](ipolyline_props.md) VertexParamsArray - Массив параметров вершин в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ipolyline_vertexvisible.md "К следующему разделу")](ipolyline_props.md "На уровень выше")](ipolyline_vertexparams.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipolyline.md)

Тип данных: VARIANT

Значения свойства:

| Массив SafeArray типа VT_ARRAY | VT_DISPATCH. |  |
| --- | --- |
  
Синтаксис Automation:

| VertexParamsArray = iObject.VertexParamsArray; | Получить свойство ([* ](1.md)) |
| --- | --- |
| VertexParamsArray = iObject.GetVertexParamsArray(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_VertexParamsArray( &VertexParamsArray ) | Получить свойство |
| --- | --- |
  
Примечание.

1\. Свойство доступно только для чтения.

2\. Свойство позволяет получить массив SAFEARRAY параметров всех вершин. Массив VT_DISPATCH, которые можно преобразовать в интерфейсы [ICurveVertexParam](icurvevertexparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |