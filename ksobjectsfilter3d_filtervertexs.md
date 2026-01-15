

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейс фильтрации объектов документа-модели (Интерфейс ksObjectsFilter3D) ](ksobjectsfilter3d.md) > [IObjectsFilter3D - свойства ](ksobjectsfilter3d_props.md) filterVertexs - Фильтровать вершины | Scroll [ [ [ ](ck1750127.md "К следующему разделу")](ksobjectsfilter3d_props.md "На уровень выше")](ksobjectsfilter3d_filterfaces.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobjectsfilter3d.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- разрешить фильтрацию вершин, |
| --- | --- |
| FALSE | \- запретить фильтрацию вершин. |
  
Синтаксис Automation:

| filterVertexs = iObjFilter3D.filterVertexs; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObjFilter3D.filterVertexs = filterVertexs; | Установить свойство ([* ](1.md)) |
| filterVertexs = iObjFilter3D.GetFilterVertexs(); | Получить свойство ([**](2.md)) |
| iObjFilter3D.SetFilterVertexs(filterVertexs); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| filterVertexs = iObjFilter3D.GetFilterVertexs(); | Получить свойство |
| --- | --- |
| iObjFilter3D.SetFilterVertexs(filterVertexs); | Установить свойство |
  
Примечание:

1\. После установки свойства равным TRUE флаг [Фильтровать все](ksobjectsfilter3d_filterall.md) снимается.

2\. Если после установки флага равным FALSE все флаги для типов объектов окажутся равными FALSE, то будет включено свойство Фильтровать все.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |