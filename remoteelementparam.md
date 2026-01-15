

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров объектов оформления чертежа ](bk1738515.md) RemoteElementParam - Структура параметров объекта "Выносной элемент" | Scroll [ [ [ ](structroughpar.md "К следующему разделу")](bk1738515.md "На уровень выше")](structqualityitemparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksRemoteElementParam](ksremoteelementparam.md).

| unsigned short | style | стиль текста. если style = INDICATIN_TEXT_LINE_ARR, то pText - массив TEXT_LINE_ARR, если style = 0, то pText = TEXT_LINE_ARR, |
| --- | --- | --- |
| long | signType | тип значка из перечислителя [LtRemoteElmSignType,](ltremoteelmsigntype.md) |
| double | x | координаты центра выносного элемента, |
| double | y |
| double | width | ширина (для прямоугольника и скругленного прямоугольника), |
| double | height | высота (для прямоугольника и скругленного прямоугольника), |
| double | smooth | высота (для прямоугольника и скругленного прямоугольника), |
| double | radius | радиус окружности (для окружности), |
| double | shelfX; | координаты начала полки, |
| double | shelfY |
| int | shelfDir | направление полки: 1 - вправо; -1- влево, 2 - вверх, 3 - вниз, |
| reference | pText | если style = INDICATIN_TEXT_LINE_ARR, то pText = TEXT_LINE_ARR - динамический массив строк текста, если style = 0, то pText = CHAR_STR_ARR или CHAR_STR_ARR_W - динамический массив строк символов текста шероховатости. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |