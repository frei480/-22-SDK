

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) InsertNull - Настройка начала блока: вставлять нули перед числом | Scroll [ [ [ ](ispecificationtuning_linktype.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_insertdash.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| InsertNull = iObject.InsertNull | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.InsertNull = InsertNull | Установить свойство ([* ](1.md)) |
| InsertNull = iObject.GetInsertNull() | Получить свойство ([**](2.md)) |
| iObject.SetInsertNull (InsertNull) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_InsertNull (&InsertNull) | Получить свойство |
| --- | --- |
| iObject->put_InsertNull (InsertNull ) | Установить свойство |
  
Значения свойства:

| TRUE | \- вставлять нули перед числом, |
| --- | --- |
| FALSE | \- не вставлять нули перед числом. |
  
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