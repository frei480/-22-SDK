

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IRough3D ](irough3d.md) > [IRough3D - методы ](irough3d_methods.md) BasePosition - Установить точку начала выносной линии или привязки знака | Scroll [ [ [ ](irough3d_getbaseposition.md "К следующему разделу")](irough3d_methods.md "На уровень выше")](irough3d_baseobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](irough3d.md)

Синтаксис Automation:

BOOL SetBasePosition( double * x,

double * x,

double * z );

Синтаксис COM:

HRESULT SetBasePosition( double * x,

double * y,

double * z,

IModelObject * Object,

BOOL * Result);

Входные параметры:

| x, y, z | \- координаты точки начала выносной линии или привязки знака. |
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