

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс IMathSurface3D ](imathsurface3d.md) > [IMathSurface3D - методы ](imathsurface3d_methods.md) PointProjection - Проекция точки на поверхность | Scroll [ [ [ ](isurfacecontainer.md "К следующему разделу")](imathsurface3d_methods.md "На уровень выше")](imathsurface3d_nearpointprojection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathsurface3d.md)

Синтаксис Automation :

VARIANT PointProjection( double X, double Y, double Z, double VX, double VY, double VZ, BOOL Extended );

Синтаксис COM:

HRESULT PointProjection( double X, double Y, double Z, double VX, double VY, double VZ, BOOL Extended, VARIANT * Result );

Возвращаемое значение:

|  | Массив Safearray VT_ARRAY | VT_R8 параметрических координат точек поверхности в последовательности U1, V1, U2, V2.... |
| --- | --- |
  
Входные параметры:

| X, Y, Z | \- координаты точки, |
| --- | --- |
| VX, VY, VZ | \- направление вектора, |
| Extended | \- TRUE - учитывать продолжение. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |