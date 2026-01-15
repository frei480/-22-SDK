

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IPolyLine ](ipolyline.md) > [IPolyLine - свойства ](ipolyline_props.md) VertexVisible - Видимость свободных вершин 3D ломаной | Scroll [ [ [ ](ipolyline_methods.md "К следующему разделу")](ipolyline_props.md "На уровень выше")](ipolyline_vertexparamsarray.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipolyline.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- вершины видимые, |
| --- | --- |
| FALSE | \- вершины невидимые. |
  
Синтаксис Automation:

| VertexVisible = iObject.VertexVisible; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.VertexVisible = VertexVisible; | Установить свойство ([* ](1.md)) |
| VertexVisible = iObject.GetVertexVisible(); | Получить свойство ([**](2.md)) |
| iObject.SetVertexVisible(VertexVisible); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_VertexVisible (&VertexVisible) | Получить свойство |
| --- | --- |
| iObject->put_VertexVisible (VertexVisible) | Установить свойство |
  
Примечание.

Свойство позволяет получить/установить видимость свободных вершин 3D ломаной.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |