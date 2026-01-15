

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс параметров параметризации группы объектов (Интерфейсы ksParametrizationParam, IParametrizationParam) ](ksparametrizationparam.md) > [ksParametrizationParam - свойства ](ksparametrizationparam_props.md) nearestPoints - Совпадение точек | Scroll [ [ [ ](ksparametrizationparam_parallel.md "К следующему разделу")](ksparametrizationparam_props.md "На уровень выше")](ksparametrizationparam_horizontal.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksparametrizationparam.md)

Тип данных: VARIANT_BOOL

Синтаксис Automation:

| nearestPoints = iParametrizationParam.nearestPoints | Получить свойство ([* ](1.md)) |
| --- | --- |
| iParametrizationParam.nearestPoints = nearestPoints | Установить свойство ([* ](1.md)) |
| nearestPoints = iParametrizationParam.GetNearestPoints() | Получить свойство ([**](2.md)) |
| iParametrizationParam.SetNearestPoints( nearestPoints ) | Установить свойство ([**](2.md)) |
  
Примечание:

1\. Если nearestPoints = TRUE, то при совпадении точек у объектов в параметризуемой группе на объекты накладывается ограничения на совпадение точек.

2\. Параметр используется совместно с [pointsLimit](ksparametrizationparam_pointslimit.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |