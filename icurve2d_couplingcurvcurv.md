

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ICurve2D ](icurve2d.md) > [ICurve2D - методы ](icurve2d_methods.md) CouplingCurvCurv - Расчет скруглений для двух кривых | Scroll [ [ [ ](icurve2d_getdistancepointpoint.md "К следующему разделу")](icurve2d_methods.md "На уровень выше")](icurve2d_calculatepolygonbystep.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurve2d.md)

Синтаксис Automation:

VARIANT CouplingCurvCurv( LPDISPATCH * Curve2,

double Radius );

Синтаксис COM:

HRESULT CouplingCurvCurv( ICurve2D * Curve2,

double Radius,

VARIANT * Result );

Входные параметры:

| Curve2 | \- указатель на интерфейс второй кривой, |
| --- | --- |
| Radius | \- радиус скругления. |
  
Возвращаемое значение:

|  | \- Массив SAFEARRAY структуры сопряжения VT_ARRAY | VT_R8. Данные возвращаются в следующей последовательности: • double xc, yc - координаты центра сопрягающей окружности, • double x1, y1 - координаты первой точки сопряжения, • double x2, y2 - координаты второй точки сопряжения. |
| --- | --- |
  
Примечание:

Метод позволяет рассчитать скругления для двух кривых.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |