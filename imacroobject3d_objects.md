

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Макрообъекты 3D ](bc2753948.md) > [Интерфейс IMacroObject3D ](imacroobject3d.md) > [IMacroObject3D - свойства ](imacroobject3d_propers.md) Objects - Внутренние объекты макро | Scroll [ [ [ ](imacroobject3d_propertyobjecteditable.md "К следующему разделу")](imacroobject3d_propers.md "На уровень выше")](imacroobject3d_label.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imacroobject3d.md)

Тип данных: VARIANT

Синтаксис Automation:

| Objects = Object.Objects | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Objects = Objects | Установить свойство ([* ](1.md)) |
| Objects = Object.GetObjects() | Получить свойство ([**](2.md)) |
| Object.SetObjects( Objects ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Objects( &Objects ) | Получить свойство |
| --- | --- |
| Object.put_Objects( Objects ) | Установить свойство |
  
Примечание:

Список объектов возвращается в виде массива SAFEARRAY объектов LPDISPATCH ( VT_ARRAY | VT_DISPATCH).

Если объект один, возвращается VARIANT с типом VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |