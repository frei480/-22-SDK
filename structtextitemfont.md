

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров текста ](bk1742729.md) TextItemFont - Структура параметров шрифта компоненты строки текста | Scroll [ [ [ ](structtextitemfontw.md "К следующему разделу")](bk1742729.md "На уровень выше")](structtextlineparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksTextItemFont](kstextitemfont.md).

| char | fontName [MAX_TEXT_LENGTH] | имя шрифта, |
| --- | --- | --- |
| double | height | высота шрифта (в миллиметрах), |
| double | ksu | коэффициент сужения символов, |
| unsigned | long color | цвет символов, |
| unsigned int | bitVector | битовый вектор, определяющий начертание символов (наклон, толщину, подчеркивание, тип составной части - дробь, отклонение и т.д.). |
  
Примечание.

При использовании Unicode следует использовать структуру параметров [TextItemFontW](structtextitemfontw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |