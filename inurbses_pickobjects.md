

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс INurbses ](inurbses.md) > [INurbses - методы ](inurbses_methods.md) PickObjects - Собрать объекты по лучу | Scroll [ [ [ ](ipoints.md "К следующему разделу")](inurbses_methods.md "На уровень выше")](inurbses_convert.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbses.md)

Синтаксис Automation:

LPDISPATCH ConvertEx( LPDISPATCH Curve, ksNurbsByPointsAproximationTypeEnum AproximationType, double Step );

Синтаксис COM:

HRESULT ConvertEx( [in]IDrawingObject * Curve, ksNurbsByPointsAproximationTypeEnum AproximationType, double Step, INurbs ** Result);

Входные параметры:

| Curve | \- указатель на кривую, |
| --- | --- |
| AproximationType | \- способ аппроксимации, |
| Step | \- шаг аппроксимации. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс кривой в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |