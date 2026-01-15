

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс IControlPoints ](icontrolpoints.md) > [IControlPoints - свойства ](icontrolpoints_props.md) ControlPoint - Указатель на элемент, заданный по индексу | Scroll [ [ [ ](icontrolpoints_methods.md "К следующему разделу")](icontrolpoints_props.md "На уровень выше")](icontrolpoints_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontrolpoints.md)

Тип данных: указатель на интерфейс [IControlPoint](icontrolpoint.md)

Синтаксис Automation:

| ControlPoint = Object.ControlPoint( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| ControlPoint = Object.GetControlPoint( Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ControlPoint( Index, &ControlPoint ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | VT_I4 - индекс объекта. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса может использоваться индекс в коллекции и reference объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |