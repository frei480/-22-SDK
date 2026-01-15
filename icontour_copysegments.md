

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IContour ](icontour.md) > [IContour - методы ](icontour_methods.md) CopySegments - Объекты вида для добавления в контур в виде SAFEARRAY'я DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](icontour_removecontourgaps.md "К следующему разделу")](icontour_methods.md "На уровень выше")](icontour_copycurve.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontour.md)

Синтаксис Automation:

BOOL CopySegments( VARIANT Val,

BOOL DeleteSource );

Синтаксис COM:

HRESULT CopySegments( [in] VARIANT Val,

[in] VARIANT_BOOL DeleteSource,

[out, retval] VARIANT_BOOL * PVal );

Входные параметры:

| Val | \- массив SAFEARRAY типа VT_ARRAY | VT_DISPATCH, содержащий объекты вида (отрезки, дуги и т. п.) для добавления в контур, |
| --- | --- |
| DeleteSource | \- удалить исходные объекты. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |