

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksSetSpcDescription - Установить указатель на интерфейс параметров описания спецификации для указанного документа | Scroll [ [ [ ](ksspecification_kssetspcobjectattributenumber.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_kssetcurrentspcobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksSetSpcDescription](kssetspcdescription.md).

Синтаксис Automation:

long ksSetSpcDescription (long index,

LPDISPATCH param,

short state);

Входные параметры:

| index | \- индекс (номер) описания спецификации в документе (-1 - текущее описание), |
| --- | --- |
| param | \- указатель на интерфейс параметров описания спецификации [ksSpcDescrParam](ksspcdescrparam.md), |
| state | \- состояние описания спецификации: TRUE - текущее, FALSE - не текущее. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Метод изменяет параметры описания спецификации и/или делает его активным, если state = TRUE.

2\. Если param = NULL - меняется только состояние.

3\. Для документа-спецификации параметр index не используется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |