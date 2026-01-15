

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Интерфейс IConditionIntersect ](iconditionintersect.md) > [IConditionIntersect - методы ](iconditionintersect_methods.md) InitByObjects - Инициализация по объектам | Scroll [ [ [ ](ilinearcentres.md "К следующему разделу")](iconditionintersect_methods.md "На уровень выше")](iconditionintersect_getintersectpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconditionintersect.md)

Синтаксис Automation:

BOOL InitByObjects( LPDISPATCH Curve1, LPDISPATCH Curve2, double * X1, double * Y1, double * X2, double * Y2, BOOL RemoteLine1Visible, BOOL RemoteLine2Visible );

Синтаксис COM:

HRESULT InitByObjects( IKompasAPIObject * Curve1, IKompasAPIObject * Curve2, double * X1, double * Y1, double * X2, double * Y2, BOOL RemoteLine1Visible, BOOL RemoteLine2Visible, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
  
Входные параметры:

| Curve1 | \- первая кривая, |
| --- | --- |
| Curve2 | \- вторая кривая, |
| X1, Y1 | \- координаты точки на первой кривой, |
| X2, Y2 | \- координаты точки на второй кривой, |
| RemoteLine1Visible | \- признак видимости первой кривой. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |