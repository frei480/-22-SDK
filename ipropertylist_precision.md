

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyList ](ipropertylist.md) > [IPropertyList - свойства ](ipropertylist_props.md) Precision - Точность сравнения | Scroll [ [ [ ](ipropertylist_readonly.md "К следующему разделу")](ipropertylist_props.md "На уровень выше")](ipropertylist_minvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylist.md)

Тип данных: double.

Синтаксис Automation:

| Precision = iObject.Precision | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Precision = Precision | Установить свойство ([* ](1.md)) |
| Precision = iObject.GetPrecision() | Получить свойство([**](2.md)) |
| iObject.SetPrecision(Precision) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Precision(&Precision) | Получить свойство |
| --- | --- |
| iObject->put_Precision(Precision) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить точность сравнения значений в списке. Сравнение происходит при добавлении значения в список [IPropertyList::Add](ipropertylist_add.md).

2\. Если добавляемое значение в списке есть, то оно не добавляется при установке значения [IPropertyControl::Value](ipropertycontrol_value.md).

3\. Если устанавливается значение, которое есть в списке, оно селектируется при поиске [IPropertyList::Find](ipropertylist_find.md).

4\. Свойство работает для вещественных типов списка: ksControlListReal, ksControlListLength, ksControlListAngle.

5\. По умолчанию устанавливается точность 0.000001.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |