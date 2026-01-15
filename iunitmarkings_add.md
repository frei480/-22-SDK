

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IUnitMarkings ](iunitmarkings.md) > [IUnitMarkings - методы ](iunitmarkings_methods.md) Add - Создать обозначение узла и добавить его в коллекцию | Scroll [ [ [ ](iunitnumbers.md "К следующему разделу")](iunitmarkings_methods.md "На уровень выше")](iunitmarkings_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunitmarkings.md)

Синтаксис Automation:

LPDISPATCH Add;

Синтаксис COM:

HRESULT Add( IUnitMarking** Result);

Возвращаемое значение:

|  | \- Указатель на интерфейс обозначения узла [IUnitMarking](iunitmarking.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новый интерфейс обозначения узла. После получения нового интерфейса нужно задать параметры обозначения узла и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |