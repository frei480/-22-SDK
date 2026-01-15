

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров графических объектов ](bk1735830.md) InsertFragmentParam - Структура параметров вставки фрагмента | Scroll [ [ [ ](structinsertfragmentparamw.md "К следующему разделу")](bk1735830.md "На уровень выше")](structhotpointdescription1.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksInsertFragmentParam](ksinsertfragmentparam.md).

| PlacementParam | place | положение вставки фрагмента (PlacementParam), |
| --- | --- | --- |
| unsigned char | insertType | тип вставки фрагмента (0 - взять в документ, 1 - внешней ссылкой, 3 - локальный фрагмент), |
| unsigned char | multiLayer | признак размещения объектов фрагмента по слоям (0 - объекты на одном слое, 1 - объекты на разных слоях, |
| char | fileName [MAX_TEXT_LENGTH] | имя файла фрагмента или "\0" для локального фрагмента, |
| char | comment [MAX_TEXT_LENGTH | имя вставки. |
  
[Структура параметров положения вставки PlacementParam...](structplacementparam.md)

Примечание.

При использовании Unicode следует использовать структуру параметров [InsertFragmentParamW](structinsertfragmentparamw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |