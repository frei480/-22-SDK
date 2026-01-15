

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnItem ](ispecificationcolumnitem.md) > [ISpecificationColumnItem - свойства ](ispecificationcolumnitem_props.md) Value - Значение элемента | Scroll [ [ [ ](ispecificationcolumnitem_valuetype.md "К следующему разделу")](ispecificationcolumnitem_props.md "На уровень выше")](ispecificationcolumnitem_key.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnitem.md)

Тип данных: VARIANT

Синтаксис Automation:

| Value = iObject.Value | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Value = Value | Установить свойство ([* ](1.md)) |
| Value = iObject.GetValue() | Получить свойство ([**](2.md)) |
| iObject.SetValue( Value ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Value( &Value ) | Получить свойство |
| --- | --- |
| iObject->put_Value( Value ) | Установить свойство |
  
Примечание:

Позволяет получить и установить значение элемента колонки объекта спецификации.

В зависимости от типа значения [ValueType](ispecificationcolumnitem_valuetype.md) возвращаемое значение имеет тип:

•ksValueTypeInteger - VT_I4 (long),

•ksValueTypeFloat - VT_R8 (double),

•ksValueTypeString - VT_BSTR (строка).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |