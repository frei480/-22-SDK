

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IBoolean ](iboolean.md) > [IBoolean - свойства ](iboolean_propers.md) Bodies - Массив тел | Scroll [ [ [ ](iboolean_baseobject.md "К следующему разделу")](iboolean_propers.md "На уровень выше")](iboolean_propers.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iboolean.md)

Тип данных: VARIANT

Синтаксис Automation:

| Bodies = Object.Bodies | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Bodies = Bodies | Установить свойство ([* ](1.md)) |
| Bodies = Object.GetBodies() | Получить свойство ([**](2.md)) |
| Object.SetBodies( Bodies ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Bodies( &Bodies ) | Получить свойство |
| --- | --- |
| Object.put_Bodies( Bodies ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать массив тел, участвующих в операции.

Массив возвращается в виде массива SAFEARRAY тел LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |