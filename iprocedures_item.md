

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IProcedures ](iprocedures.md) > [IProcedures - свойства ](iprocedures_props.md) Item - Команда, заданная по имени или по индексу | Scroll [ [ [ ](iprocedures_itembyid.md "К следующему разделу")](iprocedures_props.md "На уровень выше")](iprocedures_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocedures.md)

Тип данных: указатель на интерфейс [IProcedure](iprocedure.md)

Синтаксис Automation:

| Item = iObject.Item (v) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Item = iObject.GetItem (v) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Item (v. &Item) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (VARIANT) | Index ( VARIANT ), \- если передано целочисленное значение, то оно интерпретируется как индекс процедуры в коллекции, \- если передано строковое значение, то оно интерпретируется как имя процедуры. |
| --- | --- |
  
Примечание:

Свойство позволяет получить интерфейс библиотечной команды по имени или по индексу в коллекции команд.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |