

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) ShowInfoByObjects - Выдавать информацию по объектам (для исполнений более 10) | Scroll [ [ [ ](ispecificationtuning_showlistcountissameformat.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_showembodimentwithoutvariables.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowInfoByObjects = iObject.ShowInfoByObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowInfoByObjects = ShowInfoByObjects | Установить свойство ([* ](1.md)) |
| ShowInfoByObjects = iObject.GetShowInfoByObjects() | Получить свойство ([**](2.md)) |
| iObject.SetShowInfoByObjects (ShowInfoByObjects) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowInfoByObjects (&ShowInfoByObjects ) | Получить свойство |
| --- | --- |
| iObject->put_ShowInfoByObjects (ShowInfoByObjects) | Установить свойство |
  
Значения свойства:

| TRUE | \- выдавать информацию по объектам, |
| --- | --- |
| FALSE | \- выдавать информацию блоками. |
  
Примечание:

Позволяет выбрать способ отображения информации.

Свойство имеет смысл, если число исполнений, введенное в общих настройках спецификации, больше, чем количество колонок бланка спецификации, предназначенное для ввода количества на исполнение, становятся доступны выбора способа отображения информации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |