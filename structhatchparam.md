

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) HatchParam - Структура параметров штриховки | Scroll [ [ [ ](structhatchparamex.md "К следующему разделу")](bk1735830.md "На уровень выше")](structhatchlineparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksHatchParam](kshatchparam.md).

| unsigned short | style | \- стиль штриховки, |
| --- | --- | --- |
| double | ang | \- угол штриховки, |
| double | step | \- шаг штриховки, |
| double | width | \- ширина полосы штриховки (0 - штриховать всю область), |
| double | x, y | \- базовая точка (нужна только для отрисовки штриховки), |
| reference | pBoundaries | \- временная группа - границы штриховки. |
  
[Системные стили штриховок...](hstyles.md)

Примечание:

Параметр pBoundaries используется для функций GetObjParam и ksHatch.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |