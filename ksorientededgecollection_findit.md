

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Массив ориентированных ребер (Интерфейсы ksOrientedEdgeCollection, IOrientedEdgeCollection) ](ksorientededgecollection.md) > [IOrientedEdgeCollection - методы ](ksorientededgecollection_methods.md) FindIt - Получить индекс элемента в массиве | Scroll [ [ [ ](ksorientededgecollection_first.md "К следующему разделу")](ksorientededgecollection_methods.md "На уровень выше")](ksorientededgecollection_getcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksorientededgecollection.md)

Синтаксис Automation:

long FindIt (LPDISPATCH entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| -1 | \- если элемент не найден. |
  
Синтаксис COM:

unsigned long FindIt (LPORIENTEDEDGE entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| SYS_MAX_UINT | \- если элемент не найден. |
  
Входные параметры:

| entity | \- указатель на интерфейс компонента [ksOrientedEdge](ksorientededge.md) или [IOrientedEdge](ksorientededge.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |