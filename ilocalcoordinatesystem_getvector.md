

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - методы ](ilocalcoordinatesystem_methods.md) GetVector - Получить вектора направлений главных осей | Scroll [ [ [ ](ilocalcoordinatesystem_initbymatrix3d.md "К следующему разделу")](ilocalcoordinatesystem_methods.md "На уровень выше")](ilocalcoordinatesystem_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Синтаксис Automation:

BOOL GetVector( ksObj3dTypeEnum axis,

double * x,

double * y,

double * z );

Синтаксис COM:

HRESULT GetVector( [in] ksObj3dTypeEnum axis,

[out] double * x,

[out] double * y,

[out] double * z,

[out, retval] * Result );

Входные параметры:

| axis | \- тип оси из перечисления [ksObj3dTypeEnum](obj3dtype.md); допустимые типы: \- o3d_axisOX, \- o3d_axisOY \- o3d_axisOZ. |
| --- | --- |
  
Выходные параметры:

| x | \- координата X вектора направления оси, |
| --- | --- |
| y | \- координата Y вектора направления оси, |
| z | \- координата Z вектора направления оси. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха; |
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