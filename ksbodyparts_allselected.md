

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс частей тела (Интерфейсы ksBodyParts, IBodyParts) ](ksbodyparts.md) > [IBodyParts - свойства ](ksbodyparts_props.md) AllSelected - Признак включения или выключения из расчета всех частей тела | Scroll [ [ [ ](ksbodyparts_methods.md "К следующему разделу")](ksbodyparts_props.md "На уровень выше")](ksbodyparts_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksbodyparts.md)

Тип данных:BOOL.

Значения свойства:

| TRUE | \- выбраны все части, |
| --- | --- |
| FALSE | \- не все части выбраны. |
  
Синтаксис Automation:

| AllSelected = iPart.AllSelected | Получить свойство([* ](1.md)) |
| --- | --- |
| iPart.AllSelected = AllSelected | Установить свойство ([* ](1.md)) |
| AllSelected = iPart.GetAllSelected() | Получить свойство ([**](2.md)) |
| iPart.SetAllSelected(AllSelected ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если нужно включить или выключить все части из расчета или узнать, включены ли все части, то для ускорения используется это свойство. Для этой же цели можно анализировать или изменять каждую часть отдельно.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |