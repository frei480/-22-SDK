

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) LayoutName - Имя файла библиотеки стилей | Scroll [ [ [ ](ispecificationdescription_needrebuild.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_delegatemode.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BSTR

Синтаксис Automation:

| LayoutName = iObject.LayoutName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.LayoutName = LayoutName | Установить свойство ([* ](1.md)) |
| LayoutName = iObject.GetLayoutName() | Получить свойство ([**](2.md)) |
| iObject.SetLayoutName (LayoutName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LayoutName (&LayoutName) | Получить свойство |
| --- | --- |
| iObject->put_LayoutName (LayoutName) | Установить свойство |
  
Примечание:

1\. Свойство позволяет получить и установить имя библиотеки стилей, из которой будет взят стиль спецификации для данного описания.

2\. После изменения параметров оформления нужно вызвать метод [Update](ispecificationdescription_update.md), чтобы новые данные вступили в силу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |