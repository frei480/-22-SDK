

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) CurveStyleParam - Структура параметров стиля кривой | Scroll [ [ [ ](structcurvestyleparamw.md "К следующему разделу")](bk1735830.md "На уровень выше")](structcurvepicture.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](structcurvestyleparam_example.md)

Аналог данных параметров при использовании Automation - интерфейс [ksCurveStyleParam](kscurvestyleparam.md).

| char | name[TEXT_LENGTH] | имя стиля, |
| --- | --- | --- |
| unsigned long | color | цвет, |
| double | paperWidth | толщина линии на бумаге ("толщина пера"), |
| unsigned char | screenWidth | толщина линии на экране (в пикселах), |
| unsigned char | curveType | набор полей, определяющих тип кривой (0 - сплошная, 1 - прерывистая 2 - прерывистая, содержащая картинки), |
| reference | pattern | для прерывистой кривой - динамический массив параметров участков штриховой кривой, |
| unsigned char | even | для прерывистой кривой: 1 - кривая всегда оканчивается штрихами 0 - кривая оканчивается "как получится". |
  
[Структура параметров CurvePattern...](structcurvepattern.md)

[Структура параметров CurvePatternEx...](structcurvepatternex.md)

[Параметры пера пользовательского стиля линии...](thicknesstypes.md)

Примечания:

1\. В качестве параметра pattern для прерывистой кривой используется динамический массив CURVE_STYLE, содержащий структуры параметров участков CurvePattern, а для прерывистой кривой, содержащей картинки, - динамический массив CURVE_STYLE_EX со структурами CurvePatternEx.

2\. Параметр curveType представляет собой набор полей, задающих тип кривой и толщину пера при отрисовке этой кривой.

3\. Например, если curveType = 1|LIKE_BASIC_LINE, то линия прерывистая с параметрами пера, как у системной основной линии.

При использовании Unicode следует использовать структуру параметров [CurveStyleParamW ](structcurvestyleparamw.md)[.](structcurvestyleparamw.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |