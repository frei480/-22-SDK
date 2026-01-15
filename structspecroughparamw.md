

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров объектов оформления чертежа ](bk1738515.md) SpecRoughParamW - Структура параметров знака неуказанной шероховатости (Unicode) | Scroll [ [ [ ](structtechnicaldemandparam.md "К следующему разделу")](bk1738515.md "На уровень выше")](structspecroughparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksSpecRoughParam](ksspecroughparam.md).

| unsigned short | style | номер стиля текста, |
| --- | --- | --- |
| unsigned char | sign | тип знака (0 - вид обработки не устанавливается, 1 - обработка удалением слоя материала, 2 - обработка без удаления слоя материала), |
| unsigned char | t | наличие знака в скобках (0 - нет знака, 1 - есть знак), |
| wchar_t | s[TEXT_LENGTH] | текст. |
  
Примечание.

При использовании ANSI следует использовать структуру параметров [SpecRoughParam](structspecroughparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |