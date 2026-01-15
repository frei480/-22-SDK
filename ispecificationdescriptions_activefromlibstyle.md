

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescriptions ](ispecificationdescriptions.md) > [ISpecificationDescriptions - свойства ](ispecificationdescriptions_props.md) ActiveFromLibStyle - Текущее описание, соответствующее библиотечному стилю | Scroll [ [ [ ](ispecificationdescriptions_description.md "К следующему разделу")](ispecificationdescriptions_props.md "На уровень выше")](ispecificationdescriptions_active.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescriptions.md)

Тип данных: Указатель на интерфейс [ISpecificationDescription](ispecificationdescription.md)

Синтаксис Automation:

| ActiveFromLibStyle = Object.ActiveFromLibStyle | Получить свойство ([* ](1.md)) |
| --- | --- |
| ActiveFromLibStyle = Object.GetActiveFromLibStyle() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ActiveFromLibStyle( &ActiveFromLibStyle )) | Получить свойство |
| --- | --- |
  
Возвращаемое значение:

| \ | \- если текущее описание соответствует своему описанию-источнику в библиотеке, то просто возвращается оно же, |
| --- | --- |
|  | \- если текущее описание не соответствует своему описанию-источнику в библиотеке, то возвращается новое описание, созданное по описанию-источнику и сделанное текущим, |
|  | \- если текущего описания нет или для текущего описания не найдено описание-источник (не найдена библиотека-источник), то возвращается NULL. |
  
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