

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IRotated ](irotated.md) > [IRotated - свойства ](irotated_props.md) Profile - Сечение для операции вращения | Scroll [ [ [ ](irotated_rotatedtype.md "К следующему разделу")](irotated_props.md "На уровень выше")](irotated_direction.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](irotated.md)

Тип данных: указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| Profile = Object.Profile | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Profile = Profile | Установить свойство ([**](2.md)) |
| Profile = Object.GetProfile() | Получить свойство ([**](2.md)) |
| Object.SetProfile( Profile ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Profile( &Profile ) | Получить свойство |
| --- | --- |
| Object.put_Profile( Profile ) | Установить свойство |
  
Свойство позволяет устанавливать и получать объект, определяющий форму сечения операции. Это может быть эскиз, грань, кривая 3D.

Примечание:

Если в эскизе, задающем сечение, присутствует ось, и ось не задана свойством [IRotated::Axis](irotated_axis.md), то для построения операции будет использоваться ось из эскиза.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |