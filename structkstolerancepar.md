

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров объектов оформления чертежа ](bk1738515.md) ksTolerancePar - Структура параметров обозначения допуска формы | Scroll [ [ [ ](structleaderparam.md "К следующему разделу")](bk1738515.md "На уровень выше")](structcutlineparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksToleranceParam](kstoleranceparam.md).

| unsigned char | tBase | число от 1 до 8, определяющее [возможные положения базовой точки,](tbaseparam.md) |
| --- | --- | --- |
| unsigned short | style | стиль текста (0 - стиль по умолчанию), |
| double | x, y | координаты базовой точки, |
| unsigned char | type | ориентация таблицы допуска (0 - горизонтально, 1- вертикально), |
| reference | branchArr | динамический массив опор (структур [ToleranceBranch](structtolerancebranch.md)), |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |