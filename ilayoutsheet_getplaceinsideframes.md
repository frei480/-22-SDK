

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Листы и оформление ](bb2345331.md) > [Интерфейс ILayoutSheet ](ilayoutsheet.md) > [ILayoutSheet - методы ](ilayoutsheet_methods.md) GetPlaceInsideFrames - Выдать свободное место внутри рамок | Scroll [ [ [ ](ilayoutsheet_update.md "К следующему разделу")](ilayoutsheet_methods.md "На уровень выше")](ilayoutsheet_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayoutsheet.md)

Синтаксис Automation:

BOOL GetPlaceInsideFrames( double* Left, double* Top, double* Right, double* Bottom);

Синтаксис COM:

HRESULT GetPlaceInsideFrames([out] double* Left, [out] double* Top, [out] double* Right, [out] double* Bottom, [out, retval] VARIANT_BOOL * Val);

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| Left, Top | \- координата верхней левой точки, |
| --- | --- |
| Right, Bottom | \- координата нижней правой точки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |