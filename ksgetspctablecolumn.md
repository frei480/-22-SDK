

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcTableColumn - Получить количество колонок для стиля спецификации в текущем документе | Scroll [ [ [ ](ksgettuningspcstyleparam.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcstyleparamw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetspctablecolumn_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcTableColumn](ksspecification_ksgetspctablecolumn.md).

Синтаксис:

int ksGetSpcTableColumn (char * nameLib,

unsigned int numb,

unsigned char additioanalCol);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификаций, |
| --- | --- |
| numb | \- номер стиля в библиотеке, |
| additioanalCol | \- признак колонок: 0 - колонки таблицы спецификации, 1 - дополнительные колонки. |
  
Возвращаемое значение:

| количество колонок для стиля спецификации в текущем документе. | -в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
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