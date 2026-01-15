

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс параметров параметризации группы объектов (Интерфейсы ksParametrizationParam, IParametrizationParam) ](ksparametrizationparam.md) > [ksParametrizationParam - свойства ](ksparametrizationparam_props.md) perpendicular - Перпендикулярность | Scroll [ [ [ ](ksparametrizationparam_pointslimit.md "К следующему разделу")](ksparametrizationparam_props.md "На уровень выше")](ksparametrizationparam_parallel.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksparametrizationparam.md)

Тип данных: VARIANT_BOOL

Синтаксис Automation:

| perpendicular = iParametrizationParam.perpendicular | Получить свойство ([* ](1.md)) |
| --- | --- |
| iParametrizationParam.perpendicular = perpendicular | Установить свойство ([* ](1.md)) |
| perpendicular = iParametrizationParam.GetPerpendicular() | Получить свойство ([**](2.md)) |
| iParametrizationParam.SetPerpendicular (perpendicular) | Установить свойство ([**](2.md)) |
  
Примечание:

1\. Если perpendicular = TRUE, то на параллельные отрезки в группе накладывается ограничения на перпендикулярность.

2\. Допуск на отклонение от перпендикулярности [angleLimit](ksparametrizationparam_anglelimit.md) должно быть в интервале [0...10] градусов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |