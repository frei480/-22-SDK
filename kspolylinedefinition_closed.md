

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы пространственных кривых ](int_pr_curve.md) > [Ломаная ( Интерфейсы ksPolyLineDefinition и IPolygonalLineDefinition) ](kspolylinedefinition.md) > [IPolygonalLineDefinition - свойства ](kspolylinedefinition_props.md) Closed - Признак замкнутости ломаной | Scroll [ [ [ ](kspolylinedefinition_vertexvisible.md "К следующему разделу")](kspolylinedefinition_props.md "На уровень выше")](kspolylinedefinition_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspolylinedefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- замкнутая ломаная, |
| --- | --- |
| FALSE | \- разомкнутая ломаная. |
  
Синтаксис Automation:

| Closed = iPolyLine.Closed | Получить свойство ([* ](1.md)) |
| --- | --- |
| iPolyLine.Closed = Closed | Установить свойство([* ](1.md)) |
| Closed = iPolyLine.GetClosed() | Получить oсвойство ([**](2.md)) |
| iPolyLine.SetClosed(Closed) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iPolyLine->get_Closed(&closed) | Получить свойство |
| --- | --- |
| iPolyLine->put_Closed(closed) | Установить свойство |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |