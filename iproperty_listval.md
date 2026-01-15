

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IProperty ](iproperty.md) > [IProperty - свойства ](iproperty_props.md) ListVal - Список значений | Scroll [ [ [ ](iproperty_maxvalue.md "К следующему разделу")](iproperty_props.md "На уровень выше")](iproperty_isvariable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iproperty.md)

Тип данных: VARIANT

Синтаксис Automation:

| ListVal = Object.ListVal | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ListVal = ListVal | Установить свойство ([* ](1.md)) |
| ListVal = Object.GetListVal() | Получить свойство ([**](2.md)) |
| Object.SetListVal( ListVal ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ListVal( &ListVal ) | Получить свойство |
| --- | --- |
| Object.put_ListVal( ListVal ) | Установить свойство |
  
Свойство позволяет задать и получить список значений свойства.

Примечание:

Для свойства с типом данных ksPropertyDataTypeDouble значение должно иметь тип VT_ARRAY|VT_R8.

Для свойства с типом данных ksPropertyDataTypeLong значение должно иметь тип VT_ARRAY|VT_I4.

Для свойства с типом данных ksPropertyDataTypeString значение должно иметь тип VT_ARRAY|VT_BSTR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |