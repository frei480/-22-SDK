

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuningSection ](ispecificationtuningsection.md) > [ISpecificationTuningSection - свойства ](ispecificationtuningsection_props.md) SubsectionOn - Деление на подразделы включено | Scroll [ [ [ ](ispecificationtuningsection_subsections.md "К следующему разделу")](ispecificationtuningsection_props.md "На уровень выше")](ispecificationtuningsection_sortobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuningsection.md)

Тип данных: BOOL

Синтаксис Automation:

| SubsectionOn = iObject.SubsectionOn | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SubsectionOn = SubsectionOn | Установить свойство ([* ](1.md)) |
| SubsectionOn = iObject.GetSubsectionOn() | Получить свойство ([**](2.md)) |
| iObject.SetSubsectionOn (SubsectionOn) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SubsectionOn (&SubsectionOn) | Получить свойство |
| --- | --- |
| iObject->put_SubsectionOn (SubsectionOn) | Установить свойство |
  
Значения свойства:

| TRUE | \- деление на подразделы включено, |
| --- | --- |
| FALSE | \- деление на подразделы выключено. |
  
Примечание:

Позволяет включать и отключать деление раздела на подразделы. Если деление на подразделы включено, объекты внутри раздела будут располагаться с учетом порядка подраздела. Подразделы располагаются в разделе в порядке возрастания номеров.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |