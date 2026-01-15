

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IComponentPositioner7](icomponentpositioner7.md) > [IComponentPositioner7 - методы](icomponentpositioner7_methods.md) InitAxisByPoints - Установить ось по точкам | Scroll [ [ [ ](icomponentpositioner7_initplane.md "К следующему разделу")](icomponentpositioner7_methods.md "На уровень выше")](icomponentpositioner7_initaxis.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](icomponentpositioner7.md)

Синтаксис Automation:

BOOL InitAxisByPoints( double X1, double Y1, double Z1, double X2, double Y2, double Z2 );

Синтаксис COM:

HRESULT InitAxisByPoints( double X1, double Y1, double Z1, double X2, double Y2, double Z2, BOOL * Result );

Возвращаемое значение:

| TRUE | -в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X1, Y1, Z1 | \- координаты первой точки оси, |
| --- | --- |
| X2, Y2, Z2 | \- координаты второй точки оси. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |