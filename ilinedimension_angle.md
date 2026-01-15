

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс ILineDimension ](ilinedimension.md) > [ILineDimension - свойства ](ilinedimension_props.md) Angle - Угол наклона размера | Scroll [ [ [ ](ilinedimension_orientation.md "К следующему разделу")](ilinedimension_props.md "На уровень выше")](ilinedimension_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinedimension.md)

Тип данных: double

Синтаксис Automation:

| Angle = Object.Angle | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.Angle = Angle | Установить свойство ([* ](1.md)) |
| Angle = Object.GetAngle() | Получить свойство ([**](2.md)) |
| Object.SetAngle( Angle ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Angle( &Angle ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_Angle( Angle ) | Установить свойство ([* ](1.md)) |
  
Примечание:

1\. Свойство позволяет задавать угол наклона выносных линий размера.

2\. Свойство используется при создании размера, параллельного объекту. Свойство [ILineDimension::Orientation](ilinedimension_orientation.md) должно быть равно ksLinDParallel.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |