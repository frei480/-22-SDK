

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcTableColumn - Получить количество колонок для стиля спецификации в текущем документе | Scroll [ [ [ ](ksspecification_ksgettuningspcstyleparam.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspcstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcTableColumn](ksgetspctablecolumn.md).

Синтаксис Automation:

long ksGetSpcTableColumn (BSTR nameLib,

long numb,

short additioanalCol);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификаций, |
| --- | --- |
| numb | \- номер стиля в библиотеке, |
| additioanalCol | \- признак колонок: 0 - видимые колонки таблицы спецификации, 1 - дополнительные колонки. |
  
Возвращаемое значение:

|  | \- количество колонок для стиля спецификации в текущем документе. |
| --- | --- |
  
Примечания:

1\. Если документ - спецификация, то параметры nameLib и numb не используются.

2\. Если количество исполнений больше числа колонок "количество" в бланке спецификации, то количество колонок выдается с учетом всех исполнений.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |