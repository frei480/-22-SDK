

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IConicCurve3D](iconiccurve3d.md) > [IConicCurve3D - методы](iconiccurve3d_methods.md) GetPoint - Получить координату точки | Scroll [ [ [ ](iconiccurve3d_setpoint.md "К следующему разделу")](iconiccurve3d_methods.md "На уровень выше")](iconiccurve3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconiccurve3d.md)

Синтаксис Automation:

BOOL GetPoint( ksConicCurve3DParameterEnum Index, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetPoint( ksConicCurve3DParameterEnum Index, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Index | \- индекс вершины из перечисления [ksConicCurve3DParameterEnum](ksconiccurve3dparameterenum.md) |
| --- | --- |
  
Выходные параметры:

| X, Y, Z | \- координаты точки. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |