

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IMateConstraint3D ](imateconstraint3d.md) > [IMateConstraint3D - методы ](imateconstraint3d_methods.md) > [Интерфейс IUnionsComponents ](iunionscomponents.md) > [IUnionsComponents - методы ](iunionscomponents_methods.md) Add - Создает новый элемент и добавляет егов коллекцию | Scroll [ [ [ ](imateinterval.md "К следующему разделу")](iunionscomponents_methods.md "На уровень выше")](iunionscomponents_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunionscomponents.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( IUnionComponents ** Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IUnionComponents](iunioncomponents.md). |
| --- | --- |
  
Примечания:

Метод позволяет создать новый интерфейс операции объединения компонентов.

После получения нового интерфейса нужно задать параметры операции и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |