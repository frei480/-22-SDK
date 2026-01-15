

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров спецификации ](bk1738516.md) DocAttachedSpcParamW - Структура параметров документа, подключенного к объекту спецификации (Unicode) | Scroll [ [ [ ](structnumbertypeattrparam.md "К следующему разделу")](bk1738516.md "На уровень выше")](structdocattachedspcparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksDocAttachedSpcParam](ksdocattachedspcparam.md).

| wchar_t | fileName [MAX_TEXT_LENGTH] | имя файла подключенного документа, |
| --- | --- | --- |
| wchar_t | comment [MAX_TEXT_LENGTH] | комментарий к подключенному документу, |
| unsigned char | transmit | признак передачи в документ изменений в объекте спецификации (0 - не передавать в изменения в документ, 1 - передавать в изменения в документ). |
  
Примечание.

При использовании ANSI следует использовать структуру параметров [DocAttachedSpcParam](structdocattachedspcparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |