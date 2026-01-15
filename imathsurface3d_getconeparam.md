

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс IMathSurface3D ](imathsurface3d.md) > [IMathSurface3D - методы ](imathsurface3d_methods.md) GetConeParam - Получить параметры конической поверхности | Scroll [ [ [ ](imathsurface3d_getderivativeu.md "К следующему разделу")](imathsurface3d_methods.md "На уровень выше")](imathsurface3d_getboundaryuvnurbs.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathsurface3d.md)

Синтаксис Automation:

BOOL GetConeParam( double * Height, double * Angle, double * Radius );

Синтаксис COM:

HRESULT GetConeParam( double * Height, double * Angle, double * Radius, BOOL * Result ) ;

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| Height | \- Высота, |
| --- | --- |
| Angle | \- Угол, |
| Radius | \- Радиус. |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |