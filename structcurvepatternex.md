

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) CurvePatternEx - Структура параметров участка штриховой кривой (расширенная) | Scroll [ [ [ ](structcurvepatternexw.md "К следующему разделу")](bk1735830.md "На уровень выше")](structcurvepattern.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksCurvePatternEx](kscurvepatternex.md).

| double | visibleSeg | длина видимого участка, |
| --- | --- | --- |
| double | invisibleSeg | длина невидимого участка, |
| double | dx, dy | положение базовой точки ("нуля") картинки относительно начала образца, |
| unsigned char | pictureType | тип картинки (0 - картинка в виде массивов ломаных линий, 1 - картинка в виде фрагмента), |
| [CurvePicture](structcurvepicture.md) | picture | структура параметров картинки, состоящей из ломаных линий, |
| char | frwName[TEXT_LENGTH] | имя фрагмента-источника картинки. |
  
Примечания:

1\. Какой из параметров - picture или frwName используется, определяется значением параметра pictureType.

2\. Картинка в виде фрагмента используется только в функции AddStyle (при создании стиля).

3\. При использовании Unicode следует использовать структуру параметров [CurvePatternExW](structcurvepatternexw.md)[.](structcurvepatternexw.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |