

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [ICurve3D - методы ](kscurve3d_methods.md) GetDerivativeTT - Получить вторую производную по T | Scroll [ [ [ ](kscurve3d_getderivativettt.md "К следующему разделу")](kscurve3d_methods.md "На уровень выше")](kscurve3d_getderivativet.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurve3d.md)

Синтаксис Automation:

BOOL GetDerivativeTT (double paramT, double * x, double *y, double *z);

Синтаксис COM:

BOOL GetDerivativeTT (double paramT, double * x, double *y, double *z);

Входной параметр:

| paramT | \- значение параметра T в параметрическом представлении кривой. |
| --- | --- |
  
Выходные параметры:

| x, y, z | \- вторая производная по T. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Граничные значения параметра T получаются при помощи методов [GetParamMin](kscurve3d_getparammin.md) и [GetParamMax](kscurve3d_getparammax.md). Координата точки возвращается в координатах компонента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |