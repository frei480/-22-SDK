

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IContour ](icontour.md) > [IContour - методы ](icontour_methods.md) CopyCurve - Добавить сегмент | Scroll [ [ [ ](icontour_copysegments.md "К следующему разделу")](icontour_methods.md "На уровень выше")](icontour_clear.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontour.md)

Синтаксис Automation:

BOOL CopyCurve( LPDISPATCH Curve,

BOOL DeleteSource );

Синтаксис COM:

HRESULT CopyCurve( [in] IDrawingObject * Curve,

[in] VARIANT_BOOL DeleteSource,

[out, retval] VARIANT_BOOL* Result );

Входные параметры:

| Curve | \- объект для добавления в контур, |
| --- | --- |
| DeleteSource | \- удалить исходный объект. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

После добавления сегментов в контур требуется вызов метода [IDrawingObject::Update](idrawingobject_update.md), в котором эти сегменты будут добавлены в 2D кривую. (При условии совпадения точек сегментов с точностью до 1e-3).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |