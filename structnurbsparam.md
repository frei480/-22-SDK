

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) NurbsParam - Структура параметров кривой NURBS | Scroll [ [ [ ](structnurbspointparam.md "К следующему разделу")](bk1735830.md "На уровень выше")](structmathpointparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksNurbsParam](ksnurbsparam.md).

| unsigned char | degree | порядок NURBS (степень полинома + 1), от 3 до 10, |
| --- | --- | --- |
| unsigned char | close | признак замыкания сплайна (0 - незамкнутый, 1 - замкнутый), |
| unsigned short | style | стиль линии, |
| reference | pPoint | динамический массив точек сплайна (NurbsPointParam), |
| reference | pKnot | динамический массив узлов сплайна, |
| unsigned char | periodic | признак периодичности сплайна (0 - сплайн непериодический, 1 - сплайн периодический). |
  
[Системные стили линий...](lstyles.md)

[Структура параметров точки NURBS (NurbsPointParam)...](structnurbspointparam.md)

Примечание:

1\. Параметр periodic используется только для функции GetObjParam.

2\. Если для описания NURBS выбран вариант ALLPARAM или SHEET_ALLPARAM, то способ заполнения массивов pPoint и kPoint определяется значением параметра Close:

•Если Close=0 (NURBS замкнут) - параметры с разжатым узловым вектором,

•Если Close=1 (NURBS разомкнут) - параметры с зажатым узловым вектором.

Если для описания NURBS выбран вариант NURBS_CLAMPED_PARAM или NURBS_CLAMPED_SHEETPARAM, то, вне зависимости от значения параметра Close, возвращаются параметры с зажатым узловым вектором.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |