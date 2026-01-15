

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [Параметры трехмерных NURBS (Интерфейсы ksNurbs3dParam,INurbs3dParam) ](ksnurbs3dparam.md) > [INurbs3dParam - методы ](ksnurbs3dparam_methods.md) GetMinMaxParameters - Получить параметры кривой | Scroll [ [ [ ](ksnurbs3dparam_getnurbspoints3dparams.md "К следующему разделу")](ksnurbs3dparam_methods.md "На уровень выше")](ksnurbs3dparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbs3dparam.md)

Синтаксис Automation:

BOOL GetMinMaxParameters (BOOL closed, double * tMin, double * tMax);

Синтаксис COM:

BOOL GetMinMaxParameters (BOOL closed, double * tMin, double * tMax);

Входные параметры:

| Closed | \- TRUE - получение параметров для замкнутого представления, \- FALSE - получение параметров для разомкнутого представления. |
| --- | --- |
  
Выходные параметры:

| tMin | \- значение минимального параметра, |
| --- | --- |
| tMax | \- значение максимального параметра. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |