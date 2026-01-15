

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) CopyObjects - Копировать объекты | Scroll [ [ [ ](ikompasdocument2d1_createhyperlink.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_clearundo.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

VARIANT CopyObjects( VARIANT Objects,

LPDISPATCH * params );

Синтаксис COM:

HRESULT CopyObjects( VARIANT Objects,

ICopyObjectParam * params,

VARIANT * Result );

Входные параметры:

| Objects | \- объект или массив объектов для копирования ( VARIANT типа VT_DISPATCH или VT_ARRAY | VT_DISPATCH ), |
| --- | --- |
| params | \- указатель на интерфейс параметров копирования [ICopyObjectParam](icopyobjectparam.md). |
  
Возвращаемое значение:

|  | Объект или массив копий объектов ( VARIANT типа VT_DISPATCH или VT_ARRAY | VT_DISPATCH ). |
| --- | --- |
  
Примечание:

Метод позволяет создать атрибут по номеру типа атрибута.

Способ копирования зависит от типа интерфейса параметров копирования:

•[ICopyObjectParam](icopyobjectparam.md) \- параметры копирования,

•[ICurveCopyObjectParam](icurvecopyobjectparam.md) \- параметры копирования по кривой,

•[ICircleCopyObjectParam](icirclecopyobjectparam.md) \- параметры копирования по окружности,

•[ICircularCopyObjectParam](icircularcopyobjectparam.md) \- параметры копирования по концентрической сетке,

•[IMeshCopyObjectParam](imeshcopyobjectparam.md) \- параметры копирования по сетке.

Нужный интерфейс параметров копирования можно получить с помощью функции [IKompasDocument1::GetInterface](ikompasdocument1_getinterface.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |