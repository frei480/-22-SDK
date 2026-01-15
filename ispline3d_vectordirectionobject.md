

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - свойства ](ispline3d_props.md) VectorDirectionObject - Направляющий объект вектора в точке сопряжения | Scroll [ [ [ ](ispline3d_vectororientation.md "К следующему разделу")](ispline3d_props.md "На уровень выше")](ispline3d_vertexparamsarray.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Тип данных: Указатель на интерфейс [IModelObject](imodelobject.md).

Синтаксис Automation:

| VectorDirectionObject = Object.VectorDirectionObject( PointIndex, VectorIndex ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.VectorDirectionObject( PointIndex, VectorIndex ) = VectorDirectionObject; | Установить свойство ([* ](1.md)) |
| VectorDirectionObject = Object.GetVectorDirectionObject( PointIndex, VectorIndex ); | Получить свойство ([**](2.md)) |
| Object.SetVectorDirectionObject( PointIndex, VectorIndex, VectorDirectionObject ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_VectorDirectionObject( PointIndex, VectorIndex, &VectorDirectionObject ) | Получить свойство |
| --- | --- |
| Object.put_VectorDirectionObject( PointIndex, VectorIndex, VectorDirectionObject ) | Установить свойство |
  
Входные параметры:

| long PointIndex | \- индекс точки. |
| --- | --- |
| VectorIndex | \- cпособ создания сопряжения в заданной вершине сплайна из перечисления [ksTransitionVectorIndexEnum](kstransitionvectorindexenum.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |