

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument3D1 ](ikompasdocument3d1.md) > [IKompasDocument3D1 - методы ](ikompasdocument3d1_methods.md) PickModelObjects - Собрать объекты по лучу | Scroll [ [ [ ](ikompasdocument3d1_sethiddenobjects.md "К следующему разделу")](ikompasdocument3d1_methods.md "На уровень выше")](ikompasdocument3d1_findobjectbyassociationgeometry.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d1.md)

Синтаксис Automation:

VARIANT PickModelObjects( VARIANT PickRay, LPDISPATCH FilterParam );

Синтаксис COM:

HRESULT PickModelObjects( VARIANT PickRay, IFindObject3DParameters * FilterParam, VARIANT * Result );

Возвращаемое значение:

|  | \- Массив SafeAray VT_ARRAY | VT_DISPATCH найденных объектов. |
| --- | --- |
  
Входные параметры:

| PickRay | \- Параметры вектора взгляда, полученные из функции [IDocumentFrame::GetPickRay](idocumentframe_getpickray.md), |
| --- | --- |
| FilterParam | \- Интерфейс дополнительных параметров фильтрации [IFindObject3DParameters](ifindobject3dparameters.md). |
  
Примечание

Параметры фильтрации передавать в функцию не обязательно. Если параметры не заданы, то вернутся все найденные объекты, которые можно самостоятельно обработать.

Параметры фильтрации позволяют отфильтровывать объекты по типу объекта.

Также есть возможность подписаться на события [ksFindObject3DParametersNotify](ksfindobject3dparametersnotify.md), что позволяет делать дополнительные проверки подходящих объектов.

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |