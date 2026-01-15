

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetQualityNames - Получить указатель на динамический массив полей допусков ksDynamicArray, которые поддерживают размер dimValue и не превышают указанных отклонений | Scroll [ [ [ ](kompasobject_ksgetqualitycontensparam.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetqualitydefects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksGetQualityNames](ksgetqualitynames.md).

Синтаксис Automation:

long ksGetQualityNames (LPDISPATCH names,

double dimValue,

double high,

double low,

short system,

short withLimitation);

Входные параметры:

| names | \- указатель на динамический массив [ksDynamicArray](ksdynamicarray.md) типа CHAR_STR_ARR, |
| --- | --- |
| dimValue | \- номинал, |
| high | \- верхнее отклонение, |
| low | \- нижнее отклонение, |
| system | \- система: 1 - отверстия, 0 - вала, |
| withLimitation | \- признак учета ограничений: 0 - без учёта ограничений, 1 - с учётом ограничений, наложенных в системе. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |