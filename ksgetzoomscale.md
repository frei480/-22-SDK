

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции управления масштабом ](zoom_fncts_common.md) ksGetZoomScale - Получить масштаб и центр изменения масштаба окна графического документа | Scroll [ [ [ ](kssetzoomscale.md "К следующему разделу")](zoom_fncts_common.md "На уровень выше")](zoom_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetzoomscale_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetZoomScale](ksdocument2d_ksgetzoomscale.md).

Синтаксис:

int ksGetZoomScale (double *x, double *y, double *scale);

Выходные параметры:

| x, y | \- координаты (в СК вида) точки центра изменения масштаба, |
| --- | --- |
| scale | \- коэффициент изменения масштаба изображения. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |