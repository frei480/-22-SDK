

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) HatchStyleParamW - Структура параметров стиля штриховки (Unicode) | Scroll [ [ [ ](structhotpointdescription.md "К следующему разделу")](bk1735830.md "На уровень выше")](structhatchstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksHatchStyleParam](kshatchstyleparam.md).

| wchar_t | name [TEXT_LENGTH] | имя стиля штриховки, |
| --- | --- | --- |
| double | step | шаг штриховки по умолчанию, |
| double | ang | угол наклона, |
| MathPointParam | refPoint | базовая точка штриховки, |
| double | width | ширина полосы штриховки, |
| unsigned long | color | цвет штриховки (по умолчанию FREE_COLOR (0xff000000l)), |
| unsigned char | mayChangeAngle | признак, показывающий, разрешено ли менять угол наклона штриховки, |
| unsigned char | mayChangeWidth | признак, показывающий, разрешено ли менять ширину полосы штриховки, |
| unsigned char | mayChangeSpace | признак, показывающий, разрешено ли менять шаг (масштаб) штриховки, |
| unsigned char | isScalable | признак изменения расстояния между линиями штриховки (1 - по масштабу, 0 - по шагу), |
| reference | arrLineParam | массив структур параметров линий, участвующих в штриховке [HatchLineParam .](structhatchlineparam.md) |
  
[Структура параметров MathPointParam...](structmathpointparam.md)

Примечание.

При использовании ANSI следует использовать структуру параметров [HatchStyleParam](structhatchstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |