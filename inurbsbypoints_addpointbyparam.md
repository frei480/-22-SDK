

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс INurbsByPoints ](inurbsbypoints.md) > [INurbsByPoints - методы ](inurbsbypoints_methods.md) AddPointByParam - Добавить новую точку с параметрами | Scroll [ [ [ ](inurbsbypoints_getpointparam.md "К следующему разделу")](inurbsbypoints_methods.md "На уровень выше")](inurbsbypoints_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbsbypoints.md)

Синтаксис Automation:

BOOL AddPointByParam( long Index, double X, double Y,

ksNurbsByPointsPointConstraintsEnum ConstraintsType,

double * DerivativeLenght, double * DerivativeAngle, double * Curvature );

Синтаксис COM:

HRESULT AddPointByParam( long Index, double X, double Y,

ksNurbsByPointsPointConstraintsEnum ConstraintsType, double * DerivativeLenght,

double * DerivativeAngle, double * Curvature, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Index | \- индекс добавляемой точки, |
| --- | --- |
| X | \- координата точки по X, |
| Y | \- координата точки по Y, |
| ConstraintsType | \- вариант управления точкой сплайна, |
| DerivativeLenght | \- длина вектора производной, |
| DerivativeAngle | \- угол вектора производной, |
| Curvature | \- величина кривизны. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |