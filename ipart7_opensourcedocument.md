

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) OpenSourceDocument - Открытие документа-источника на редактирование | Scroll [ [ [ ](ipart7_rebuildmodel.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_mirroringplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

LPDISPATCH OpenSourceDocument( IOpenDocumentParam * Param );

Синтаксис COM:

HRESULT OpenSourceDocument( IOpenDocumentParam * Param, IKompasDocument3D * * Result );

Возвращаемое значение:

Указатель на интерфейс документа [IKompasDocument3D](ikompasdocument3d.md).  
---  
  
Входные параметры:

| Param | \- Указатель на интерфейс параметров открытия документа [IOpenDocumentParam](iopendocumentparam.md). |
| --- | --- |
  
Версия Компас v18.1

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |