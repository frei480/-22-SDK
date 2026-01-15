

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


| [API интерфейсов. Версия 7](applicate.md) > [2D математика ](mathematick.md) > [Интерфейс IMath2D ](imath2d.md) > [IMath2D - методы ](imath2d_methods.md) PolyLine - Временная математическая полилиния | Scroll [ [ [ ](imath2d_rotate.md "К следующему разделу")](imath2d_methods.md "На уровень выше")](imath2d_nurbs.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imath2d.md)

Синтаксис Automation:

LPDISPATCH PolyLine( VARIANT Points,

BOOL Closed );

Синтаксис COM:

HRESULT PolyLine( VARIANT Points,

BOOL Closed,

ICurve2D ** Result );

Входные параметры:

| Points | \- массив SAFEARRAY | VT_R8 координат точек полилинии, |
| --- | --- |
| Closed | \- признак замкнутости кривой. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс математической кривой [ICurve2D](icurve2d.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать временную математическую полилинию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |