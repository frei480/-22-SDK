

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - свойства ](ispline3d_props.md) VertexParams - Получение параметров вершины ломаной | Scroll [ [ [ ](ispline3d_vertexparamsarray.md "К следующему разделу")](ispline3d_props.md "На уровень выше")](ispline3d_vertexcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Тип данных: Указатель на интерфейс параметров вершины ломаной [ICurveVertexParam](icurvevertexparam.md)

Синтаксис Automation:

| VertexParams = iObject.VertexParams( Index ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| VertexParams = iObject.GetVertexParams( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_VertexParams( Index, &VertexParams ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- индекс вершины. |
| --- | --- |
  
Примечание.

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |