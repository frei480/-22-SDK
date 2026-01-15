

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRestoredSurfaces ](irestoredsurfaces.md) > [IRestoredSurfaces - методы ](irestoredsurfaces_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](icloudpointssurface.md "К следующему разделу")](irestoredsurfaces_methods.md "На уровень выше")](irestoredsurfaces_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](irestoredsurfaces.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( IRestoredSurface * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [IRestoredSurface](irestoredsurface.md). |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс операции восстановления поверхности.

2\. После получения нового интерфейса нужно задать параметры операции и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |