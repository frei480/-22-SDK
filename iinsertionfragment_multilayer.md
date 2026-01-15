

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionObject ](iinsertionobject.md) > [Интерфейс IInsertionFragment ](iinsertionfragment.md) > [IInsertionFragment - свойства ](iinsertionfragment_props.md) MultiLayer - Многослойность | Scroll [ [ [ ](iinsertionfragment_scale.md "К следующему разделу")](iinsertionfragment_props.md "На уровень выше")](iinsertionfragment_label.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertionfragment.md)

Тип данных: BOOL.

Значения свойства:

| TRUE | \- многослойный объект, |
| --- | --- |
| FALSE | \- однослойный объект. |
  
Синтаксис Automation:

| MultiLayer = Object.MultiLayer | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.MultiLayer = MultiLayer | Установить свойство ([* ](1.md)) |
| MultiLayer = Object.GetMultiLayer() | Получить свойство ([**](2.md)) |
| Object.SetMultiLayer( MultiLayer ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_MultiLayer( &MultiLayer ) | Получить свойство |
| --- | --- |
| Object.put_MultiLayer( MultiLayer ) | Установить свойство |
  
Примечание:

Свойство позволяет устанавливать и получать признак многослойности объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |