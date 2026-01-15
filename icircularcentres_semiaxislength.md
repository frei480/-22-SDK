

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Интерфейс ICircularCentres ](icircularcentres.md) > [ICircularCentres - cвойства ](icircularcentres_props.md) SemiAxisLength - Длина полуоси | Scroll [ [ [ ](icircularcentres_x0.md "К следующему разделу")](icircularcentres_props.md "На уровень выше")](icircularcentres_semiaxisautolength.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icircularcentres.md)

Тип данных: double

Синтаксис Automation:

| SemiAxisLength = Object.SemiAxisLength( WithCenter, Index, AxisType ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.SemiAxisLength( WithCenter, Index, AxisType ) = SemiAxisLength | Установить свойство ([* ](1.md)) |
| SemiAxisLength = Object.GetSemiAxisLength( WithCenter, Index, AxisType ) | Получить свойство ([**](2.md)) |
| Object.SetSemiAxisLength( WithCenter, Index, AxisType, SemiAxisLength ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SemiAxisLength( WithCenter, Index, AxisType, &SemiAxisLength ) | Получить свойство |
| --- | --- |
| Object.put_SemiAxisLength( WithCenter, Index, AxisType, SemiAxisLength ) | Установить свойство |
  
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