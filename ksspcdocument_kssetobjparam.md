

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) ksSetObjParam - Установить параметры объекта | Scroll [ [ [ ](ksspcdocument_kssetspcsheetsb.md "К следующему разделу")](ck1881939.md "На уровень выше")](ksspcdocument_kssavetodxf.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcdocument.md)

Аналог данного метода при использовании API экспортных функций - [SetObjParam](setobjparam.md).

Синтаксис Automation:

long ksSetObjParam (long reference,

LPDISPATCH param,

long paramType);

Входные параметры:

| reference | \- указатель на объект, |
| --- | --- |
| paramType | \- тип параметров, |
| param | \- указатель на интерфейс параметров [ksUserParam](ksuserparam.md). |
  
[Типы параметров объектов...](paramtypes.md)

[Типы объектов и интерфейсы...](objtypes.md)

Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Параметр paramType может принимать значения ALLPARAM, SHEET_ALLPARAM, DOCUMENT_STATE, SPC_TUNING_PARAM.

2\. Типом объекта может быть SPC_OBJ или SPC_DOCUMENT_OBJ.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |