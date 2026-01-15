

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс IPlacement3D ](iplacement3d.md) > [IPlacement3D - методы ](iplacement3d_methods.md) GetPoint3D - Получить пространственную точку по точке на плоскости xy | Scroll [ [ [ ](iplacement3d_getpointprojectiontoxy.md "К следующему разделу")](iplacement3d_methods.md "На уровень выше")](iplacement3d_getvector.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplacement3d.md)

Синтаксис Automation:

BOOL GetPoint3D( double XIn, double YIn, double * XOut, double * YOut, double * ZOut );

Синтаксис COM:

HRESULT GetPoint3D( double XIn, double YIn, double * XOut, double * YOut, double * ZOut, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

| XIn | \- координата по X на плоскости XY, |
| --- | --- |
| YIn | \- координата по Y на плоскости XY. |
  
Выходные параметры

| YIn | \- координата по X в пространстве, |
| --- | --- |
| YOut | \- координата по Y в пространстве, |
| ZOut | \- координата по Z в пространстве. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |