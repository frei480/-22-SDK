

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) Item - Объект, заданный по индексу или по имени | Scroll [ [ [ ](iarcs3d.md "К следующему разделу")](imodelobjects_props.md "На уровень выше")](imodelobjects_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelobjects.md)

Тип данных: указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| Item = iObject.Item ( Index) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Item = iObject.GetItem ( Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Item( Index, &Item ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index ( Variant) | \- VT_BSTR - имя объекта, VT_I4 - индекс объекта. |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |