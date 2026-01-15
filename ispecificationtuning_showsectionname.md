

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) ShowSectionName - Режим отображения заголовков разделов | Scroll [ [ [ ](ispecificationtuning_supportperformance.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_showperformancefull.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowSectionName = iObject.ShowSectionName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowSectionName = ShowSectionName | Установить свойство ([* ](1.md)) |
| ShowSectionName = iObject.GetShowSectionName() | Получить свойство ([**](2.md)) |
| iObject.SetShowSectionName (ShowSectionName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowSectionName (&ShowSectionName) | Получить свойство |
| --- | --- |
| iObject->put_ShowSectionName (ShowSectionName) | Установить свойство |
  
Значения свойства:

| TRUE | \- заголовки разделов показываются в таблице спецификации, |
| --- | --- |
| FALSE | \- заголовки разделов не показываются в таблице спецификации. |
  
Примечание:

Позволяет включить или отключить показ в таблице спецификации заголовков разделов и пустых строк. Если значение свойства - FALSE, объекты показываются в таблице спецификации непрерывным списком. При этом порядок их сортировки сохраняется (в том числе учитывается принадлежность объектов к разным разделам). На отображение резервных строк значение этого свойства не влияет.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |