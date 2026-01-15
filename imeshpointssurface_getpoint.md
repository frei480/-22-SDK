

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurface ](imeshpointssurface.md) > [IMeshPointsSurface - методы ](bc2291576.md) GetPoint - Параметры точки | Scroll [ [ [ ](imeshpointssurface_initparambyface.md "К следующему разделу")](bc2291576.md "На уровень выше")](imeshpointssurface_getparams.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](imeshpointssurface.md)

Синтаксис Automation:

BOOL GetPoint( long UIndex,

long VIndex,

double * X,

double * Y,

double * Z,

double * Weight );

Синтаксис COM:

HRESULT GetPoint( long UIndex,

long VIndex,

double * X,

double * Y,

double * Z,

double * Weight,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| UIndex | \- индекс точки по U, |
| --- | --- |
| VIndex | \- индекс точки по V. |
  
Выходные параметры:

| X, Y, Z | \- координаты точки, |
| --- | --- |
| Weight | \- вес точки. |
  
Метод позволяет получить параметры точки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |