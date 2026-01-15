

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationObject ](ispecificationobject.md) > [ISpecificationObject - свойства ](ispecificationobject_props.md) Subsection - Номер подраздела | Scroll [ [ [ ](ispecificationobject_uniquenumber.md "К следующему разделу")](ispecificationobject_props.md "На уровень выше")](ispecificationobject_state.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationobject.md)

Тип данных: long

Синтаксис Automation:

| Subsection = iObject.Subsection | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Subsection = Subsection | Установить свойство ([* ](1.md)) |
| Subsection = iObject.GetSubsection() | Получить свойство ([**](2.md)) |
| iObject.SetSubsection (Subsection) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Subsection (&Subsection) | Получить свойство |
| --- | --- |
| iObject->put_Subsection (Subsection) | Установить свойство |
  
Примечание:

1\. Свойство доступно только для базового и вспомогательного объекта спецификации.

2\. Изменение этого свойства вступит в силу после вызова метода [ISpecificationObject::Update](ispecificationobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |