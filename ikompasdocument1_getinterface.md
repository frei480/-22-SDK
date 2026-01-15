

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - методы ](ikompasdocument1_methods.md) GetInterface - Получить вспомогательный интерфейс | Scroll [ [ [ ](ikompasdocument1_redrawdocument.md "К следующему разделу")](ikompasdocument1_methods.md "На уровень выше")](ikompasdocument1_getexternalfilesnamesex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Синтаксис Automation:

LPDISPATCH GetInterface( long Type );

Синтаксис COM:

HRESULT GetInterface( KompasAPIObjectTypeEnum Type,

IKompasAPIObject ** Result );

Входные параметры:

| Type | \- тип интерфейса из перечисления [KompasAPIObjectTypeEnum](kompasapiobjecttypeenum.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md). |
| --- | --- |
  
Примечание:

Метод позволяет получить вспомогательный интерфейс.

В зависимости от значения параметра Type возвращается указатель на интерфейс:

•в 2D документе:

•ksObjectCopyObjectParam - параметры копирования [ICopyObjectParam](icopyobjectparam.md)

•ksObjectCurveCopyObjectParam - параметры копирования по кривой [ICurveCopyObjectParam](icurvecopyobjectparam.md)

•ksObjectCircleCopyObjectParam - параметры копирования по окружности [ICircleCopyObjectParam](icirclecopyobjectparam.md)

•ksObjectCircularCopyObjectParam - параметры копирования по концентрической сетке [ICircularCopyObjectParam](icircularcopyobjectparam.md)

•ksObjectMeshCopyObjectParam - параметры копирования по сетке [IMeshCopyObjectParam](imeshcopyobjectparam.md)

•ksObjectFindObjectParameters - интерфейс расширенного поиска объектов [IFindObjectParameters](ifindobjectparameters.md)

•в 3D документе:

•case ksObjectReportProcess - интерфейс для управления процессом Создать отчет[IReportProcess](ireportprocess.md)

•ksObjectSaveAsDetailParam - Параметры преобразования в модель [ISaveAsDetailParam](isaveasdetailparam.md)

•ksObjectFindObject3DParameters - Параметры поиска объектов 3D [IFindObject3DParameters](ifindobject3dparameters.md)

•В 2D, 3D и документе - спецификации

•ksSpecificationObjectCreateParam - Расширенные параметры создания объекта спецификации [ISpecificationObjectCreateParam](ispecificationobjectcreateparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |