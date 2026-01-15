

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) Интерфейс ITolerance | Scroll [ [ [ ](itolerance_props.md "К следующему разделу")](bb3219840.md "На уровень выше")](irough_brancharrowinside.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс обозначения допуска формы 2D.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[ITolerance](itolerance.md)

[IToleranceParam](itoleranceparam.md)

[IBranchs](ibranchs.md)

[ITable](itable.md)

Примечание:

1\. Получить интерфейс можно, используя свойство интерфейса коллекции [ITolerances::Tolerance](itolerances_tolerance.md) или метод [ITolerances::Add](itolerances_add.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить следующие дополнительные интерфейсы:

•[IToleranceParam](itoleranceparam.md) \- интерфейс параметров допуска формы,

•[IBranchs](ibranchs.md) \- интерфейс для работы с ответвлениями,

•[ITable](itable.md) \- интерфейс таблицы.

3\. После задания параметров объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[ITolerance - свойства ](itolerance_props.md)

[ITolerance - методы ](itolerance_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |