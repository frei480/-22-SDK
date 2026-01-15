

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Отчет ](ba1711159.md) > [Интерфейс IReportProcess ](ireportprocess.md) > [Интерфейс IReportFilter ](ireportfilter.md) > [IReportFilter - методы ](ireportfilter_methods.md) GetCondition - Получить условия фильтра по индексу | Scroll [ [ [ ](ireportfilter_removecondition.md "К следующему разделу")](ireportfilter_methods.md "На уровень выше")](ireportfilter_clear.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ireportfilter.md)

Синтаксис Automation:

BOOL GetCondition( long index, VARIANT * uniqId, ksReportFiltersTypeEnum * type, VARIANT * val );

Синтаксис COM:

HRESULT GetCondition( long Index, VARIANT * UniqId, ksReportFiltersTypeEnum * Type, VARIANT * Val, BOOL * Result );

Входные параметры:

| index | \- индекс в массиве. |
| --- | --- |
  
Выходные параметры:

| uniqId | \- уникальный номер свойства VT_R8, |
| --- | --- |
| type | \- условие фильтрации, |
| val | \- значение фильтра; тип значения фильтра зависит от типа свойства, для которого задается фильтр. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Свойство только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |