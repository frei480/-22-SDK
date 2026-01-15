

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) HatchLineParamW - Структура параметров линии штриховки (Unicode) | Scroll [ [ [ ](structhatchparam.md "К следующему разделу")](bk1735830.md "На уровень выше")](structhatchlineparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksHatchLineParam](kshatchlineparam.md).

| double | x, y | точка привязки линии, |
| --- | --- | --- |
| double | dx, dy | смещение для следующей линии; dy должен быть отличен от нуля! |
| double | ang | угол наклона линии, |
| unsigned char | typeCurvStyle | признак стиля линии (0 - системный 1 - пользовательский), |
| unsigned short | style | системный стиль линии, |
| [CurveStyleParamW](structcurvestyleparamw.md) | curPar | структура параметров пользовательского стиля линии. |
  
[Системные стили линий...](lstyles.md)

Примечание.

При использовании ANSI следует использовать структуру параметров [HatchLineParam](structhatchlineparam.md)[.](structhatchlineparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |