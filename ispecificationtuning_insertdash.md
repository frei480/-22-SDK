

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) InsertDash - Настройка начала блока: вставлять тире | Scroll [ [ [ ](ispecificationtuning_insertnull.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_initialposition.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| InsertDash = iObject.InsertDash | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.InsertDash = InsertDash | Установить свойство ([* ](1.md)) |
| InsertDash = iObject.GetInsertDash() | Получить свойство ([**](2.md)) |
| iObject.SetInsertDash( InsertDash ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_InsertDash( &InsertDash ) | Получить свойство |
| --- | --- |
| iObject->put_InsertDash( InsertDash ) | Установить свойство |
  
Значения свойства:

| TRUE | \- вставлять тире перед числом, |
| --- | --- |
| FALSE | \- не вставлять тире перед числом. |
  
Примечание:

Позволяет настроить формат номеров исполнений специфицируемого изделия (номеров исполнений, располагающихся в «шапке» спецификации).

Настройка номеров исполнений имеет смысл только для групповых спецификаций.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |