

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - свойства ](ikompasdocument1_props.md) ObjectsByAttr - Массив объектов документа в виде массива SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ikompasdocument1_openversion.md "К следующему разделу")](ikompasdocument1_props.md "На уровень выше")](ikompasdocument1_metadata.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Тип данных: VARIANT типа VT_ARRAY | VT_DISPATCH

Синтаксис Automation:

| Attributes = Object.ObjectsByAttr( long Key1, long Key2, long Key3, long Key4, double Numb, VARIANT ObjectType ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Attributes = Object.ObjectsByAttr( long Key1, long Key2, long Key3, long Key4, double Numb, VARIANT ObjectType ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ObjectsByAttr( long Key1, long Key2, long Key3, long Key4, double Numb, VARIANT ObjectType, &Attributes ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Key1, Key2, Key3, Key4 | \- ключи атрибута, |
| --- | --- |
| Numb | \- уникальный номер типа атрибута, |
| ObjectType | \- тип объектов. |
  
Примечание:

1\. Свойство позволяет получать объекты с заданным типом атрибута. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |