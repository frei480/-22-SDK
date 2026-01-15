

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISplines3D ](isplines3d.md) > [ISplines3D - свойства ](isplines3d_props.md) Spline3D - Сплайн, заданный по индексу | Scroll [ [ [ ](isplines3d_methods.md "К следующему разделу")](isplines3d_props.md "На уровень выше")](isplines3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isplines3d.md)

Тип данных: указатель на интерфейс [ISpline3D](ispline3d.md)

Синтаксис Automation:

| Spline3D = Object.Spline3D( index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Spline3D = Object.GetSpline3D( index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object->get_Spline3D( index, &Spline3D ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | VT_BSTR - имя объекта, VT_I4 - индекс объекта. |
| --- | --- |
  
Примечание:

1\. В качестве индекса может использоваться индекс в коллекции и reference объекта.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |