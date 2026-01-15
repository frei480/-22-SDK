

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со стилями ](be1729661.md) > [Интерфейс IHatchStyle ](ihatchstyle.md) > [IHatchStyle -методы ](ihatchstyle_methods.md) AddLine - Добавить линию | Scroll [ [ [ ](ihatchstyle_clearlines.md "К следующему разделу")](ihatchstyle_methods.md "На уровень выше")](ihatchstyle_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ihatchstyle.md)

Синтаксис Automation:

BOOL AddLine( ICurveStyle * Style, double X, double Y, double Angle, double DX, double DY );

Синтаксис COM:

HRESULT AddLine( ICurveStyle * Style, double X, double Y, double Angle, double DX, double DY, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
  
Входные параметры:

| Style | \- пользовательский стиль кривой [ICurveStyle](icurvestyle.md), |
| --- | --- |
| X | \- начальное положение по x относительно базовой точки, |
| Y | \- начальное положение по y относительно базовой точки, |
| Angle | \- добавочный угол поворота относительно угла штриховки, |
| DX | \- смещение по направлению линии, |
| DY | \- смещение по нормали к линии. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |