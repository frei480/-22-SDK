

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс IPlane3D1 ](iplane3d1.md) > [IPlane3D- методы ](iplane3d1_methods.md) SetLimit - Установить пределы поверхности | Scroll [ [ [ ](iconjunctivepoints.md "К следующему разделу")](iplane3d1_methods.md "На уровень выше")](iplane3d1_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplane3d1.md)

Синтаксис Automation:

BOOL SetLimit( double Umin, double Vmin, double Umax, double Vmax );

Синтаксис COM:

HRESULT SetLimit( double Umin, double Vmin, double Umax, double Vmax, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Umin, Vmin, Umax, Vmax | \- новые граничные параметры поверхности. |
| --- | --- |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |