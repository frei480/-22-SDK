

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Средняя плоскость (Интерфейсы ksPlaneMiddleDefinition, IPlaneMiddleDefinition) ](ksplanemiddledefinition.md) > [IPlaneMiddleDefinition- методы ](ksplanemiddledefinition_methods.md) SetObject - Установить указатель на интерфейс опорного объекта с указанным номером | Scroll [ [ [ ](ksplaneoffsetdefinition.md "К следующему разделу")](ksplanemiddledefinition_methods.md "На уровень выше")](ksplanemiddledefinition_getsurface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplanemiddledefinition.md)

Синтаксис Automation:

VARIANT_BOOL SetObject (long Number, LPDISPATCH Val);

Синтаксис COM:

BOOL SetObject (long Number, LPENTITY Val);

Входные параметры:

| Number | \- номер объекта (1 или 2). |
| --- | --- |
| Val | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md) опорного объекта. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Позволяет задать опорный объект, на котором будет построена средняя плоскость. Опорным объектом может быть Ребро, Конструктивная ось, Грань (плоская), Конструктивная плоскость.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |