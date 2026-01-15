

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - свойства ](ikompasdocument_props.md) Active - Активность документа | Scroll [ [ [ ](ikompasdocument_changed.md "К следующему разделу")](ikompasdocument_props.md "На уровень выше")](ikompasdocument_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument.md)

Тип данных: BOOL

Синтаксис Automation:

| Active = iObject.Active | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Active = Active | Установить свойство ([* ](1.md)) |
| Active = iObject.GetActive() | Получить свойство ([**](2.md)) |
| iObject.SetActive (Active) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Active (&Active) | Получить свойство |
| --- | --- |
| iObject->put_Active (Active) | Установить свойство |
  
Примечание:

Позволяет получить активность документа. Установить можно только значение TRUE, т.е. сделать документ активным, если он неактивен. Значение FALSE игнорируется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |