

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) RegularPolygonParam - Структура параметров правильного многоугольника | Scroll [ [ [ ](structtype1.md "К следующему разделу")](bk1735830.md "На уровень выше")](structrectangleparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksRegularPolygonParam](ksregularpolygonparam.md)

| int | count | количество вершин многоугольника, |
| --- | --- | --- |
| double | xc, yc | центр вписанной или описанной окружности, |
| double | ang | угол радиус-вектора, направленного от центра к первой вершине, |
| double | radius | радиус вписанной или описанной окружности, |
| unsigned char | describe | признак описанного или вписанного многоугольника, (0 - вписанный многоугольник, 1 - описанный многоугольник), |
| unsigned short | style | стиль линии, |
| reference | pCorner | динамический массив CORNER_ARR структур параметров скругленных (или усеченных) углов CornerParam. |
  
[Системные стили линий...](lstyles.md)

[Структура параметров CornerParam..](structcornerparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |