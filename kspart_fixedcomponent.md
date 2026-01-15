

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - свойства ](kspart_props.md) fixedComponent - Состояние фиксации компонента | Scroll [ [ [ ](kspart_hidden.md "К следующему разделу")](kspart_props.md "На уровень выше")](kspart_filename.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- компонент зафиксирован, |
| --- | --- |
| FALSE | \- компонент не зафиксирован. |
  
Синтаксис Automation:

| fixedComponent = iPart.fixedComponent | Получить свойство ([* ](1.md)) |
| --- | --- |
| iPart.fixedComponent = fixedComponent | Установить свойство ([* ](1.md)) |
| fixedComponent = iPart.GetFixedComponent() | Получить свойство ([**](2.md)) |
| iPart.SetFixedComponent(fixedComponent) | Установить свойство ([**](2.md)) |
  
Примечание:

Если компонент зафиксирован, то нельзя изменить его местоположение.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |