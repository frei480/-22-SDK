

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с видами ](cm1826821.md) > [Функции работы с видами ](views_fncts_common.md) ksGetQualityNames - Получить массив полей допусков, которые поддерживают размер dimValue и не превышают указанных отклонений | Scroll [ [ [ ](kspoint3dtoassociationview.md "К следующему разделу")](views_fncts_common.md "На уровень выше")](kscreatesheetremotevieww.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetqualitynames_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksGetQualityNames](kompasobject_ksgetqualitynames.md).

Синтаксис:

int ksGetQualityNames (reference names,

double dimValue,

double high,

double low,

unsigned char system,

unsigned char withLimitation);

Входные параметры:

| names | \- указатель на динамический массив полей допусков, |
| --- | --- |
| dimValue | \- номинальное значение размера (в мм), |
| high | \- верхнее отклонение, |
| low | \- нижнее отклонение, |
| system | \- система: 1 - отверстия, 0 - вала. |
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