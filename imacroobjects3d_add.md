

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Макрообъекты 3D ](bc2753948.md) > [Интерфейс IMacroObjects3D ](imacroobjects3d.md) > [IMacroObjects3D - методы ](imacroobjects3d_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](imacroobject3d.md "К следующему разделу")](imacroobjects3d_methods.md "На уровень выше")](imacroobjects3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imacroobjects3d.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( IMacroObject3D ** Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IMacroObject3D](imacroobject3d.md). |
| --- | --- |
  
Примечания:

Метод позволяет создать новый интерфейс макрообъекта.

После получения нового интерфейса нужно задать параметры объекта и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |