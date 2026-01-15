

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Триангуляция (аппроксимирующая поверхность грани), Интерфейсы ksTessellation, ITessellation ](kstessellation.md) > [Триангуляционная пластина (Интерфейсы ksFacet, IFacet) ](ksfacet.md) > [IFacet - методы ](ksfacet_methods.md) GetTessellationIndex - Получить индекс вершины в массиве вершин триангуляционной сетки | Scroll [ [ [ ](kssphereparam.md "К следующему разделу")](ksfacet_methods.md "На уровень выше")](ksfacet_getnormal.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfacet.md)

Синтаксис Automation:

long GetTessellationIndex (long index);

Синтаксис COM:

int GetTessellationIndex (int index);

Входной параметр:

| index | \- индекс вершины в пластине. |
| --- | --- |
  
Возвращаемое значение:

| Индекс вершины в массиве вершин триангуляционной сетки | \- в случае успеха, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |