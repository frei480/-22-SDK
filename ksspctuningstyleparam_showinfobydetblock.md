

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) > [Параметры объектов спецификации ](ck1727663.md) > [Настройки спецификации (Интерфейс ksSpcTuningStyleParam) ](ksspctuningstyleparam.md) > [ksSpcTuningStyleParam - свойства ](ksspctuningstyleparam_props.md) showInfoByDetBlock - Признак, определяющий порядок представления информации в групповой спецификации | Scroll [ [ [ ](ksspctuningstyleparam_showsectionname.md "К следующему разделу")](ksspctuningstyleparam_props.md "На уровень выше")](ksspctuningstyleparam_ispolnon.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspctuningstyleparam.md)

Тип данных: short

Значения свойства:

| 0 | \- выдавать информацию блоками, |
| --- | --- |
| 1 | \- выдавать информацию по объектам. |
  
Синтаксис Automation:

| showInfoByDetBlock = iSpcTuningStyleParam.showInfoByDetBlock | Получить свойство ([* ](1.md)) |
| --- | --- |
| iSpcTuningStyleParam.showInfoByDetBlock = showInfoByDetBlock | Установить свойство ([* ](1.md)) |
| showInfoByDetBlock = iSpcTuningStyleParam.GetShowInfoByDetBlock() | Получить свойство ([**](2.md)) |
| iSpcTuningStyleParam.SetShowInfoByDetBlock(showInfoByDetBlock) | Установить свойство ([**](2.md)) |
  
Примечания:

1\. Значение данного свойства учитывается, только если количество исполнений больше, чем количество колонок, предназначенных для записи количества на исполнение.

2\. Значение данного свойства используется только для групповой спецификации (вариант Б).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |