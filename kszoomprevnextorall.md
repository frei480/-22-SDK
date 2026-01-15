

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции управления масштабом ](zoom_fncts_common.md) ksZoomPrevNextOrAll - Показать документ в предыдущем/последующем масштабе или документ целиком | Scroll [ [ [ ](kszoomscale.md "К следующему разделу")](zoom_fncts_common.md "На уровень выше")](kszoom.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kszoomprevnextorall_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksZoomPrevNextOrAll](ksdocument2d_kszoomprevnextorall.md).

Синтаксис:

int ksZoomPrevNextOrAll (unsigned char type);

Входной параметр:

| type | тип масштабирования: 0 - следующий масштаб, 1 - предыдущий масштаб, 2 - весь документ. |
| --- | --- |
  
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