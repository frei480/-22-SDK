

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [ISurface - методы ](kssurface_methods.md) GetTangentVectorU - Получить направление касательного вектора по U | Scroll [ [ [ ](kssurface_gettangentvectorv.md "К следующему разделу")](kssurface_methods.md "На уровень выше")](kssurface_getsurfaceparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssurface.md)

Синтаксис Automation:

BOOL GetTangentVectorU (double paramU, double paramV, double * x, double *y, double *z);

Синтаксис COM:

BOOL GetTangentVectorU (double paramU, double paramV, double * x, double *y, double *z);

Входные параметры:

| paramU, paramV | \- значения параметров U и V в параметрическом представлении поверхности. |
| --- | --- |
  
Выходные параметры:

| x, y, z | \- касательный вектор по U. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Граничные значения параметров U и V получаются при помощи методов [GetParamUMin](kssurface_getparamumin.md) и [GetParamUMax](kssurface_getparamumax.md) и [GetParamVMin](kssurface_getparamvmin.md) и [GetParamVMax](kssurface_getparamvmax.md). Координаты точки возвращаются в системе координат компонента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |