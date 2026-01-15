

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [ISurface - методы ](kssurface_methods.md) GetAreaEx - Получить площадь грани (ST_MIX_MM..ST_MIX_M - единицы измерения) | Scroll [ [ [ ](kssurface_getboundaryuvnurbs.md "К следующему разделу")](kssurface_methods.md "На уровень выше")](kssurface_getarea.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssurface.md)

Синтаксис Automation:

double GetAreaEx( long bitVector, double angleTolerance );

Синтаксис COM:

double GetAreaEx (unsigned long bitVector, double angleTolerance );

Входные параметры:

| bitVector | \- [единицы измерения](lentypes.md) в интервале [ST_MIX_MM..ST_MIX_M], |
| --- | --- |
| angleTolerance | \- ограничение углового отклонения при аппроксимации оболочки треугольными пластинами |
  
Возвращаемое значение:

| площадь грани | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |