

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Триангуляция (аппроксимирующая поверхность грани), Интерфейсы ksTessellation, ITessellation ](kstessellation.md) > [ITessellation - методы ](kstessellation_methods.md) GetFacetParams - Получить параметрические координаты вершин триангуляционных сетки | Scroll [ [ [ ](kstessellation_getfacetsag.md "К следующему разделу")](kstessellation_methods.md "На уровень выше")](kstessellation_getfacetsize.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kstessellation.md)

Синтаксис Automation:

BOOL GetFacetParams( VARIANT * params );

Синтаксис COM:

BOOL GetFacetParams( VARIANT * params );

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходной параметр:

| params | \- SafeArray - массив вещественных чисел - параметрических координат вершин триангуляционных сетки. Для формирование параметрических координат триангуляционной сетки требуется установить признак [ksTessellation::SetNeedParams](kstessellation_setneedparams.md). |
| --- | --- |
  
Примечание:

В массиве параметрические координаты вершин лежат в последовательности:

u, v для первой точки, u, v второй точки и т.д.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |