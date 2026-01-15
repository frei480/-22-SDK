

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров текста ](bk1742729.md) TextStyleParamW - Структура параметров стиля текста (Unicode) | Scroll [ [ [ ](bk1742730.md "К следующему разделу")](bk1742729.md "На уровень выше")](structtextstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksTextStyleParam](kstextstyleparam.md).

| wchar_t | name [TEXT_LENGTH] | имя стиля, |
| --- | --- | --- |
| double | height | высота текста шрифта, |
| double | ksu | коэффициент сужения символов, |
| double | step | шаг строк, |
| wchar_t | fontName [TEXT_LENGTH] | имя шрифта, |
| unsigned long | color | цвет, |
| unsigned char | align | выравнивание (0 - влево, 1 - по центру, 2 - вправо, 3 - на всю ширину, |
| unsigned char | bold | начертание символов (0 - не утолщенные, 1 - утолщенные), |
| unsigned char | italic | начертание символов (0 - без наклона, 1 - с наклоном), |
| unsigned char | underline | подчеркивание (0 - без подчеркивания, 1 - с подчеркиванием), |
| double | posKS | отступ красной строки (в миллиметрах), |
| double | stepParPre | интервал перед текстом, |
| double | stepParPst | интервал после текста, |
| double | leftEdge | отступ текста слева, |
| double | rightEdge | отступ текста справа. |
  
Примечание.

При использовании ANSI следует использовать структуру параметров [TextStyleParam](structtextstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |