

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcColumnType - Получить параметры колонки по ее номеру для данного объекта спецификации | Scroll [ [ [ ](ksspecification_ksgetspcdescription.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspccolumnnumb.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcColumnType](ksgetspccolumntype.md).

Синтаксис Automation:

long ksGetSpcColumnType (long spcObj,

long colNumb,

LPDISPATCH par);

Входные параметры:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| colNumb | \- номер колонки, начиная с 1. |
  
Выходной параметр:

| par | \- указатель на интерфейс параметров колонки [ksSpcColumnParam](ksspccolumnparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Типы колонок спецификации...](ctypes.md)

Примечание:

Если количество исполнений больше числа колонок Количество в бланке спецификации, то недостающие колонки исполнений "пристыкованы" справа от видимых в таблице колонок, затем "пристыкованы" дополнительные колонки

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |