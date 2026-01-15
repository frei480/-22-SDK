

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров документов ](bk1829760.md) ViewParamW - Структура параметров вида (Unicode) | Scroll [ [ [ ](bk1735830.md "К следующему разделу")](bk1829760.md "На уровень выше")](structviewparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksViewParam](ksviewparam.md).

| unsigned short | state | состояние вида, |
| --- | --- | --- |
| double | x,y | точка привязки вида, |
| double | scale | масштаб вида, |
| double | ang | угол поворота вида, |
| unsigned long | color | цвет вида в активном состоянии |
| wchar_t | name [TEXT_LENGTH] | имя вида. |
  
[Состояния видов и слоев...](layertypes.md)

Примечание.

1\. Параметры могут быть получены с помощью метода [GetObjParam](getobjparam.md) с параметром ALLPARAM.

2\. При использовании ANSI следует использовать структуру параметров [ViewParam.](structviewparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |