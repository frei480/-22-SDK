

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Массив сопряжений (Интерфейсы ksMateConstraintCollection, IMateConstraintCollection) ](ksmateconstraintcollection.md) > [Интерфейсы структуры параметров сопряжения (Интерфейсы ksMateConstraint, IMateConstraint) ](ksmateconstraint.md) > [IMateConstraint - методы ](ksmateconstraint_methods.md) SetBaseObj - Установить указатель на интерфейс объекта для сопряжения по номеру | Scroll [ [ [ ](kschoosemng.md "К следующему разделу")](ksmateconstraint_methods.md "На уровень выше")](ksmateconstraint_getfeature.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmateconstraint.md)

Синтаксис Automation:

BOOL SetBaseObj (short number, LPDISPATCH obj);

Синтаксис COM:

BOOL SetBaseObj (short number, LPENTITY obj);

Входные параметры:

| number | \- номер объекта для сопряжения (1 или 2), |
| --- | --- |
| obj | \- указатель на интерфейс объекта для сопряжения [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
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