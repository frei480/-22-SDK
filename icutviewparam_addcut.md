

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс ICutViewParam ](icutviewparam.md) > [ICutViewParam - методы ](icutviewparam_methods.md) AddCut - Добавить разрез | Scroll [ [ [ ](icutviewparam_deletecut.md "К следующему разделу")](icutviewparam_methods.md "На уровень выше")](icutviewparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutviewparam.md)

Синтаксис Automation:

long AddCut( BSTR Name,

long Number,

double X,

double Y,

BOOL ModelCut,

LPDISPATCH * Contour,

LPDISPATCH * View )

Синтаксис COM:

HRESULT AddCut( BSTR Name,

long umber,

double X,

double Y,

BOOL ModelCut,

IDrawingObject * Contour,

IView * View,

long * Index );

Входные параметры:

| Name | \- имя разреза, |
| --- | --- |
| Number | \- номер разреза, |
| X, Y | \- координаты точки, через которую пройдет секущая плоскость, |
| ModelCut | \- признак разреза, TRUE - разрез, FALSE - сечение, |
| Contour | \- контур, ограничивающий разрез, |
| View | \- опорный вид для разреза (проекционный вид для базового вида, в котором создается вырез). |
  
Возвращаемое значение:

|  | \- Индекс разреза. |
| --- | --- |
  
Примечание:

Метод позволяет добавить разрез.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |