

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров документов ](bk1829760.md) SnapOptions - Структура параметров привязок в графическом документе | Scroll [ [ [ ](structstandartsheet.md "К следующему разделу")](bk1829760.md "На уровень выше")](structsheetsize.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksSnapOptions](kssnapoptions.md).

| struct | SnapOptions | Глобальные привязки |
| --- | --- | --- |
| unsigned char | nearestPoint | Ближайшая точка |
| unsigned char | nearestMiddle | Середина |
| unsigned char | intersect | Пересечение |
| unsigned char | tangentToCurve | Касание |
| unsigned char | normalToCurve | Нормаль |
| unsigned char | grid | По сетке |
| unsigned char | xyAlign | Выравнивание |
| unsigned char | angSnap | Угловая привязка |
| unsigned char | pointOnCurve | Точка на кривой |
| unsigned int | commonOpt | Общие настройки привязок: динамически отслеживать, отображать текст, с учетом фоновых слоев, подавить привязки |
| double | angleStep | Угловой шаг для привязок |
| unsigned char | localSnap | Tип локальной привязки |
  
[Типы локальной привязки...](stypes.md)

[Общие настройки привязок...](sstypes.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |