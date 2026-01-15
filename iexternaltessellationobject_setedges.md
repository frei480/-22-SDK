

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationObject ](iexternaltessellationobject.md) > [IExternalTessellationObject - методы ](iexternaltessellationobject_methods.md) SetEdges - Установить ребра сетки | Scroll [ [ [ ](iexternaltessellationobject_setedgecolors.md "К следующему разделу")](iexternaltessellationobject_methods.md "На уровень выше")](iexternaltessellationobject_setadvancedcolor.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationobject.md)

Синтаксис Automation:

BOOL SetEdges( VARIANT points,

VARIANT edges,

VARIANT colors );

Синтаксис COM:

HRESULT SetEdges( VARIANT points,

VARIANT edges,

VARIANT colors,

BOOL * res );

Входные параметры:

| points | \- массив SafeArray VT_ARRAY | VT_R8 координат вершин. Если массив координат уже задан функцией SetTessellation, то нужно передать пустой Variant VT_ARRAY | VT_R8, |
| --- | --- |
| edges | \- массив SafeArray типа VT_ARRAY | VT_I4 индексов координат вершин, |
| colors | \- массив цветов. Массив может быть не задан - тип VARIANT-а VT_EMPTY. В этом случае используется цвет, заданный функцией SetAdvancedColor. Может быть задан один цвет - тип VARIANT-а VT_I4. Может быть задан цвет для каждой точки - тип VARIANT-а VT_ARRAY | VT_I4. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

1\. Массив ребер может содержать одно или несколько ребер. Каждое ребро может иметь две или более вершины.

2\. Для описания ребер используется последовательность:

[ [count0, i00, i01, ...] - первое ребро

[count1, i10, i11, ...] - второе ребро

...

[counti, ii0, ii1, ...]] - i-тое ребро,

где count0, count1, counti - количество вершин в ребре, i00, i01, i10, i11, ii0, ii1 - индексы координат точек из массива points.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |