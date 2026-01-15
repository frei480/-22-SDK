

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс IConjunctivePoint ](iconjunctivepoint.md) > [IConjunctivePoint - методы ](iconjunctivepoint_methods.md) GetVector - Получить вектора направлений главных осей | Scroll [ [ [ ](iconjunctivepoint_initbymatrix3d.md "К следующему разделу")](iconjunctivepoint_methods.md "На уровень выше")](iconjunctivepoint_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconjunctivepoint.md)

Синтаксис Automation:

BOOL GetVector( ksObj3dTypeEnum Axis, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetVector( ksObj3dTypeEnum Axis, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Axis | \- ось. |
| --- | --- |
  
Выходные параметры:

| X | \- координата по X, |
| --- | --- |
| Y | \- координата по Y, |
| Z | \- координата по Z. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |