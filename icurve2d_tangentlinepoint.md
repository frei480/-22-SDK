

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ICurve2D ](icurve2d.md) > [ICurve2D - методы ](icurve2d_methods.md) TangentLinePoint - Точки касания кривой и прямой из заданной точки | Scroll [ [ [ ](bb2344629.md "К следующему разделу")](icurve2d_methods.md "На уровень выше")](icurve2d_tangent.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurve2d.md)

Синтаксис Automation:

VARIANT TangentLinePoint( double X,

double Y );

Синтаксис COM:

HRESULT TangentLinePoint( double X,

double Y,

VARIANT * Result );

Входные параметры:

| X, Y | \- координаты точки. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Массив SAFEARRAY точек на кривой VT_ARRAY | VT_R8. |
| --- | --- |
  
Примечание:

Метод позволяет получить координаты точек касания кривой и прямой из заданной точки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |