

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы пространственных кривых ](int_pr_curve.md) > [Сплайн (Интерфейсы ksSplineDefinition и ISplineDefinition) ](kssplinedefinition.md) > [ISplineDefinition - методы ](kssplinedefinition_methods.md) GetParamVertex - Получить параметры вершины с указанным индексом | Scroll [ [ [ ](kssplinedefinition_insertvertex.md "К следующему разделу")](kssplinedefinition_methods.md "На уровень выше")](kssplinedefinition_getcountvertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssplinedefinition.md)

Синтаксис Automation:

BOOL GetParamVertex (long index,

double* x,

double* y,

double* z,

double* weight);

Синтаксис COM:

BOOL GetParamVertex (long index,

double* x,

double* y,

double* z,

double* weight);

Входной параметр:

| index | \- индекс вершины в массиве. |
| --- | --- |
  
Выходные параметры:

| x | \- x координата вершины, |
| --- | --- |
| y | \- y координата вершины, |
| z | \- z координата вершины, |
| weight | \- вес вершины. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |