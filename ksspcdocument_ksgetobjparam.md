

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) ksGetObjParam - Получить параметры объекта спецификации | Scroll [ [ [ ](ksspcdocument_ksgetspcdocumentpagescount.md "К следующему разделу")](ck1881939.md "На уровень выше")](ksspcdocument_ksexistobj.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcdocument.md)

Аналог данного метода при использовании API экспортных функций - [GetObjParam](getobjparam.md).

Синтаксис Automation:

long ksGetObjParam (long reference,

LPDISPATCH param,

long paramType);

Входные параметры:

| reference | \- указатель на объект, |
| --- | --- |
| paramType | \- тип параметров, |
| param | \- указатель на интерфейс параметров [ksUserParam](ksuserparam.md). |
  
[Типы параметров объектов...](paramtypes.md)

Возвращаемое значение:

| тип объекта | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Типы объектов и интерфейсы...](objtypes.md)

Примечания:

1\. Параметр paramType может принимать значения ALLPARAM, SHEET_ALLPARAM, DOCUMENT_STATE, SPC_TUNING_PARAM.

2\. Возвращаемым значением может быть SPC_OBJ или SPC_DOCUMENT_OBJ.

3\. Вызов метода с нулевыми значениями параметров param и parType позволяет получить тип объекта по его reference.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |