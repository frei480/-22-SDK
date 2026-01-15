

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) Active - Текущее описание | Scroll [ [ [ ](ispecificationdescription_baseobjects.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BOOL

Синтаксис Automation:

| Active = iObject.Active | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Active = Active | Установить свойство ([* ](1.md)) |
| Active = iObject.GetActive() | Получить свойство ([**](2.md)) |
| iObject.SetActive (Active) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Active (&Active) | Получить свойство |
| --- | --- |
| iObject->put_Active (Active) | Установить свойство |
  
Значения свойства:

| TRUE | \- описание активно, |
| --- | --- |
| FALSE | \- описание неактивно. |
  
Примечание:

1\. Свойство возвращает признак активности описания и позволяет сделать описание активным. Tо есть установить свойство можно только в TRUE.

2\. После изменения параметров оформления метод [Update](ispecificationdescription_update.md) вызывать не требуется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |