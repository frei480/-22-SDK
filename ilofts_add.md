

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ILofts ](ilofts.md) > [ILofts - методы ](ilofts_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](inurbssurfacesbycurvesmeshs.md "К следующему разделу")](ilofts_methods.md "На уровень выше")](ilofts_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilofts.md)

Синтаксис Automation:

LPDISPATCH Add( ksObj3dTypeEnum LoftType );

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum LoftType, ILoft ** Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ILoft](iloft.md). |
| --- | --- |
  
Входные параметры:

| LoftType | \- тип объекта из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс операции по сечениям.

2\. Допустимыми значениями LoftType являются:

•o3d_bossLoft, o3d_cutLoft для коллекции операций [IModelContainer::Lofts](imodelcontainer_lofts.md) ,

•o3d_LoftSurface для коллекции поверхностей [ISurfaceContainer::LoftSurfaces](isurfacecontainer_loftsurfaces.md).

3\. После получения нового интерфейса нужно задать параметры операции и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |