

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) Draw - Показывать объект | Scroll [ [ [ ](ispecificationbaseobject_drawposition.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_documents.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: BOOL

Синтаксис Automation:

| Draw = iObject.Draw | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Draw = Draw | Установить свойство ([* ](1.md)) |
| Draw = iObject.GetDraw() | Получить свойство ([**](2.md)) |
| iObject.SetDraw( Draw ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Draw( &Draw ) | Получить свойство |
| --- | --- |
| iObject->put_Draw( Draw ) | Установить свойство |
  
Значения свойства:

| TRUE | \- объект виден в таблице спецификации в любом режиме работы с ней, |
| --- | --- |
| FALSE | \- показывать объект в таблице спецификации не нужно; при этом объект не удаляется (он по-прежнему участвует в расчете номеров позиций). |
  
Примечание:

Свойство позволяет скрыть объект спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |