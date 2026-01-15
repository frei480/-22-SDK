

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) > [Интерфейс IKompasDocument3D ](ikompasdocument3d.md) > [IKompasDocument3D - свойства ](ikompasdocument3d_props.md) AttributesEx - Массив атрибутов документа в виде массива SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ikompasdocument3d_choosemanager.md "К следующему разделу")](ikompasdocument3d_props.md "На уровень выше")](ikompasdocument3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d.md)

Тип данных: VARIANT

Синтаксис Automation:

| AttributesEx = Object.AttributesEx( Key1, Key2, Key3, Key4, Numb, Objects, SourcePart ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| AttributesEx = Object.GetAttributesEx( Key1, Key2, Key3, Key4, Numb, Objects, SourcePart ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AttributesEx( Key1, Key2, Key3, Key4, Numb, Objects, SourcePart, &AttributesEx ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| key1, key2, key3, key4 | \- ключи атрибута, |
| --- | --- |
| Numb | \- уникальный номер типа атрибута, |
| Objects | \- массив VT_ARRAY | VT_DISPATCH объектов, для которых назначается атрибут, |
| SourcePart | \- указатель на интерфейс вставки детали [IPart](kspart.md). |
  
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