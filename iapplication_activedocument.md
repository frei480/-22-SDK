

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс IApplication ](iapplication.md) > [IApplication - свойства ](iapplication_props.md) ActiveDocument - Получить текущий активный документ | Scroll [ [ [ ](iapplication_applicationname.md "К следующему разделу")](iapplication_props.md "На уровень выше")](iapplication_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplication.md)

Тип данных: указатель на интерфейс [IKompasDocument](ikompasdocument.md).

Синтаксис Automation:

| ActiveDocument = iObject.ActiveDocument | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ActiveDocument = ActiveDocument | Установить свойство ([* ](1.md)) |
| ActiveDocument = iObject.GetActiveDocument() | Получить свойство([**](2.md)) |
| iObject.SetActiveDocument (ActiveDocument) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ActiveDocument (&ActiveDocument) | Получить свойство |
| --- | --- |
| iObject->put_ActiveDocument (ActiveDocument) | Установить свойство |
  
Примечание:

Свойство позволяет получить или установить текущий документ, если ни один документ не открыт.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |