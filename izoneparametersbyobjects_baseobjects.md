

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Зоны ](cu1735335.md) > [Интерфейс IZoneParametersByObjects ](izoneparametersbyobjects.md) > [IZoneParametersByObjects - свойства ](izoneparametersbyobjects_props.md) BaseObjects - Объекты | Scroll [ [ [ ](izonedivisionparametersregular.md "К следующему разделу")](izoneparametersbyobjects_props.md "На уровень выше")](izoneparametersbyobjects_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](izoneparametersbyobjects.md)

Тип данных: VARIANT

Синтаксис Automation:

| BaseObjects = Object.BaseObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BaseObjects = BaseObjects | Установить свойство ([* ](1.md)) |
| BaseObjects = Object.GetBaseObjects() | Получить свойство ([**](2.md)) |
| Object.SetBaseObjects( BaseObjects ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseObjects( &BaseObjects ) | Получить свойство |
| --- | --- |
| Object.put_BaseObjects( BaseObjects ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать опорный объект или массив опорных объектов по которым определяется суммарный габарит зоны.

Массив объектов возвращается в виде массива SAFEARRAY объектов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |