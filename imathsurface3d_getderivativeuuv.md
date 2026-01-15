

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс IMathSurface3D ](imathsurface3d.md) > [IMathSurface3D - методы ](imathsurface3d_methods.md) GetDerivativeUUV - Получить третью производную по UUV | Scroll [ [ [ ](imathsurface3d_getderivativeuv.md "К следующему разделу")](imathsurface3d_methods.md "На уровень выше")](imathsurface3d_getderivativeuuu.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathsurface3d.md)

Синтаксис Automation:

BOOL GetDerivativeUUV( double ParamU, double ParamV, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetDerivativeUUV( double ParamU, double ParamV, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| ParamU, ParamV | \- значения параметров U и V в параметрическом представлении поверхности. |
| --- | --- |
  
Выходные параметры:

| X, Y, Z | \- третья производная по UUV. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |