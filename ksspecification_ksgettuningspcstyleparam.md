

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetTuningSpcStyleParam - Получить параметры настройки спецификации документа | Scroll [ [ [ ](ksspecification_ksgetwidthcolumnspc.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspctablecolumn.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetTuningSpcStyleParam](ksgettuningspcstyleparam.md).

Синтаксис Automation:

long ksGetTuningSpcStyleParam (long index, LPDISPATCH par);

Входные параметры:

| index | \- индекс описания спецификации в документе, |
| --- | --- |
| par | \- указатель на интерфейс [ksSpcTuningStyleParam](ksspctuningstyleparam.md) структуры параметров настроек спецификации. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если index = -1, то для текущего описания спецификации.

2\. Для документа спецификации настройки можно изменить всегда.

3\. Для графического документа в случае, если документ подключен к спецификации или включен режим "Спецификация на листе".

4\. Для документа трехмерного объекта в случае, если документ подключен к спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |