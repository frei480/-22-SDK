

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции управления масштабом ](zoom_fncts_common.md) ksSetZoomScale - Задать масштаб изображения по точке и коэффициенту масштабирования | Scroll [ [ [ ](ksrefreshactivewindow.md "К следующему разделу")](zoom_fncts_common.md "На уровень выше")](ksgetzoomscale.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksSetZoomScale ( double x, double y, double scale, int viewParam );

Входные параметры:

| x, y | \- координаты (в СК вида) точки центра изменения масштаба, |
| --- | --- |
| scale | \- масштаб изображения. |
| viewParam | \- TRUE - Координаты центра в СК текущего вида, \- FALSE - Координаты центра в СК листа. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |