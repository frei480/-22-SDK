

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров объектов оформления чертежа ](bk1738515.md) ViewPointerParam - Структура параметров стрелки направления взгляда | Scroll [ [ [ ](structviewpointerparamw.md "К следующему разделу")](bk1738515.md "На уровень выше")](structtoleranceparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksViewPointerParam](ksviewpointerparam.md).

| unsigned short | style | стиль текста (0 - стиль по умолчанию), |
| --- | --- | --- |
| double | x1, y1 | координаты вершины ("острия") стрелки, |
| double | x2, y2 | координаты конечной точки стрелки, |
| double | xt, yt | координаты точки привязки текста, |
| unsigned char | type | способ задания надписи на линии (0 - текст в виде строки, 1 - динамический массив компонентов текста), |
| char | str[50] | текст на стрелке, |
| reference | pTextItem | динамический массив компонентов текста TEXT_ITEM_ARR. |
  
Примечание.

При использовании Unicode следует использовать структуру параметров [ViewPointerParamW](structviewpointerparamw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |