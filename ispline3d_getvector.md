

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - методы ](ispline3d_methods.md) GetVector - Получить направление касательного вектора (в сопаряжении) | Scroll [ [ [ ](ispline3d_getvertexcoordinatesarray.md "К следующему разделу")](ispline3d_methods.md "На уровень выше")](ispline3d_getcenterpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Синтаксис Automation:

BOOL GetVector( long PointIndex, ksTransitionVectorIndexEnum VectorIndex, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetVector( long PointIndex, ksTransitionVectorIndexEnum VectorIndex, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Входные параметры:

| PointIndex | \- индекс точки, |
| --- | --- |
| VectorIndex | \- cпособ создания сопряжения в заданной вершине сплайна из перечисления [ksTransitionVectorIndexEnum](kstransitionvectorindexenum.md). |
  
Выходные параметры:

| X, Y, Z | \- координаты направления вектора. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |