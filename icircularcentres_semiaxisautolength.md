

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Интерфейс ICircularCentres ](icircularcentres.md) > [ICircularCentres - cвойства ](icircularcentres_props.md) SemiAxisAutoLength - TRUE - ассоциативное задание длины полуоси | Scroll [ [ [ ](icircularcentres_semiaxislength.md "К следующему разделу")](icircularcentres_props.md "На уровень выше")](icircularcentres_radiuses.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icircularcentres.md)

Тип данных: BOOL

Синтаксис Automation:

| SemiAxisAutoLength = Object.SemiAxisAutoLength( WithCenter, Index, AxisType ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.SemiAxisAutoLength( WithCenter, Index, AxisType ) = SemiAxisAutoLength | Установить свойство ([* ](1.md)) |
| SemiAxisAutoLength = Object.GetSemiAxisAutoLength( WithCenter, Index, AxisType ) | Получить свойство ([**](2.md)) |
| Object.SetSemiAxisAutoLength( WithCenter, Index, AxisType, SemiAxisAutoLength ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SemiAxisAutoLength( WithCenter, Index, AxisType, &SemiAxisAutoLength ) | Получить свойство |
| --- | --- |
| Object.put_SemiAxisAutoLength( WithCenter, Index, AxisType, SemiAxisAutoLength ) | Установить свойство |
  
Входные параметры:

| BOOL | WithCenter - TRUE, устанавливать параметры центрального обозначения. |
| --- | --- |
| long | Index - индекс оси. |
| [ksSemiAxisTypeEnum](kssemiaxistypeenum.md) | AxisType - индекс полуоси. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |