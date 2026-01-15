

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) FindObjectsByPointWithParam - Найти объекты по точке | Scroll [ [ [ ](ipart7_getopendocumentparam.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_findobjectsbypointex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

VARIANT FindObjectsByPointWithParam( double X, double Y, double Z, BOOL FirstLevel, double Epsilon, IFindObject3DParameters * FilterParam );

Синтаксис COM:

HRESULT FindObjectsByPointWithParam( double X, double Y, double Z, BOOL FirstLevel, double Epsilon, IFindObject3DParameters * FilterParam, VARIANT * Result );

Входные параметры:

| X ,Y, Z | \- координаты точки, |
| --- | --- |
| FirstLevel | •TRUE - возвращать объекты только первого уровня, •FALSE - возвращать объекты из вставок, |
| Epsilon | \- погрешность, |
| FilterParam | \- параметры фильтрации [IFindObject3DParameters](ifindobject3dparameters.md). |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |