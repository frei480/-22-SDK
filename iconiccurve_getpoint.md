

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IConicCurve ](iconiccurve.md) > [IConicCurve - методы ](iconiccurve_methods.md) GetPoint - Получить точку пересечения | Scroll [ [ [ ](iconiccurve_setpoint.md "К следующему разделу")](iconiccurve_methods.md "На уровень выше")](iconiccurve_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconiccurve.md)

Синтаксис Automation :

BOOL GetPoint( ksConicCurvePontIndexEnum PointIndex, double * X, double * Y );

Синтаксис COM:

HRESULT GetPoint( ksConicCurvePontIndexEnum PointIndex, double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| PointIndex | \- индекс точки из перечисления [ksConicCurvePontIndexEnum](ksconiccurvepontindexenum.md). |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точки. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |