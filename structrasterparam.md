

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров документов ](bk1829760.md) RasterParam - Структура параметров растрового объекта | Scroll [ [ [ ](structrasterparamw.md "К следующему разделу")](bk1829760.md "На уровень выше")](structrasterformatparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksRasterParam](ksrasterparam.md).

| [PlacementParam](structplacementparam.md) | place | структура местоположения, |
| --- | --- | --- |
| char | fileName [MAX_TEXT_LENGTH] | полный путь к файлу, |
| unsigned char | embeded | признак внедрения или ссылки (1 - внедрять данные в объект, 0 - связывать объект файлом на диске). |
  
Примечание:

1\. Значение параметра embeded = 0 в данный момент не используется (связь растрового объекта с файлом на диске в КОМПАС-ГРАФИК не реализована).

2\. При использовании Unicode следует использовать структуру параметров [RasterParamW](structrasterparamw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |