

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс IPlacement3D ](iplacement3d.md) > [IPlacement3D - методы ](iplacement3d_methods.md) Rotate - Повернуть систему координат на угол вокруг оси | Scroll [ [ [ ](iplacement3d_setorigin.md "К следующему разделу")](iplacement3d_methods.md "На уровень выше")](iplacement3d_initbymatrix3d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplacement3d.md)

Синтаксис Automation:

BOOL Rotate( double X0, double Y0, double Z0, double AxisZX, double AxisZXY, double AxisZZ, double Angle );

Синтаксис COM :

HRESULT Rotate( double X0, double Y0, double Z0, double AxisZX, double AxisZXY, double AxisZZ, double Angle, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Входные параметры:

| X0 | \- первая координата точки, |
| --- | --- |
| Y0 | \- вторая координата точки, |
| Z0 | \- третья координата точки, |
| AxisZX | \- вектор "X" стандартного базиса, |
| AxisZXY | \- вектор "Y" стандартного базиса, |
| AxisZZ | \- вектор "Z" стандартного базиса, |
| Angle | \- угол поворота. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |