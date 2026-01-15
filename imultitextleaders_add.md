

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMultiTextLeaders ](imultitextleaders.md) > [IMultiTextLeaders - методы ](imultitextleaders_methods.md) Add - Создать выносную надпись к многослойным конструкциям (Добавить объект в коллекцию) | Scroll [ [ [ ](iunitmarkings.md "К следующему разделу")](imultitextleaders_methods.md "На уровень выше")](imultitextleaders_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultitextleaders.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add([out, retval] IMultiTextLeader** Result);

Возвращаемое значение:

|  | \- указатель на интерфейс [IMultiTextLeader](imultitextleader.md) |
| --- | --- |
  
Примечание:

После получения нового интерфейса нужно задать параметры объекта и вызвать метод [IDrawingObject::Update](idrawingobject_update.md). Объект в модели появится после вызова этого метода.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |