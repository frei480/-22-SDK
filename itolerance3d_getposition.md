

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс ITolerance3D ](itolerance3d.md) > [ITolerance3D - методы ](itolerance3d_methods.md) GetPosition - Получить точку, задающую положение объекта | Scroll [ [ [ ](itolerance3d_setposition.md "К следующему разделу")](itolerance3d_methods.md "На уровень выше")](itolerance3d_formattolerance.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itolerance3d.md)

Синтаксис Automation:

BOOL GetPosition ( double * x,

double * y,

double * z );

Синтаксис COM:

HRESULT GetPosition( double * x,

double * y

double * z

BOOL * Result);

Выходные параметры:

| x, y, z | \- координаты точки, задающей положение объекта. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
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