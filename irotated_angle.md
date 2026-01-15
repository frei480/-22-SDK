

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IRotated ](irotated.md) > [IRotated - свойства ](irotated_props.md) Angle - Угол вращения | Scroll [ [ [ ](irotated_angleobject.md "К следующему разделу")](irotated_props.md "На уровень выше")](irotated_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](irotated.md)

Тип данных: double

Синтаксис Automation:

| Angle = Object.Angle( Normal ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Angle( Normal ) = Angle | Установить свойство ([* ](1.md)) |
| Angle = Object.GetAngle( Normal ) | Получить свойство ([**](2.md)) |
| Object.SetAngle( Normal, Angle ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Angle( Normal, &Angle ) | Получить свойство |
| --- | --- |
| Object.put_Angle( Normal, Angle ) | Установить свойство |
  
Входные параметры:

| BOOL Normal | \- направление. |
| --- | --- |
  
Примечания:

1\. Для вращения в двух направлениях угол требуется задать дважды — для прямого и обратного направления.

2\. Если используется тип направления Средняя плоскость, то угол задается один раз. При этом он воспринимается системой как общий угол (т.е. в каждую сторону откладывается его половина).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |