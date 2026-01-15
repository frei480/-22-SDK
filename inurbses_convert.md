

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс INurbses ](inurbses.md) > [INurbses - методы ](inurbses_methods.md) Convert - Преобразовать кривую в NURBS-кривую и добавить в коллекцию | Scroll [ [ [ ](inurbses_pickobjects.md "К следующему разделу")](inurbses_methods.md "На уровень выше")](inurbses_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbses.md)

Синтаксис Automation:

LPDISPATCH Convert( LPDISPATCH * Curve );

Синтаксис COM:

HRESULT Convert( IDrawingObject * Curve,

INurbs ** Result);

Входные параметры:

| Curve | \- указатель на интерфейс кривой, которую надо преобразовать в NURBS. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс NURBS-кривой [INurbs](inurbs.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |