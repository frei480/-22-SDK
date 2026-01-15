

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjectColumnText - Получить текст из колонки определенного типа заданного исполнения объекта спецификации | Scroll [ [ [ ](ksgetspcobjectcolumntextex.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjectattributenumber.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](createspciterator_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjectColumnText](ksspecification_ksgetspcobjectcolumntext.md)

Синтаксис:

int ksGetSpcObjectColumnText (reference spcObj,

unsigned int columnType

unsigned int ispoln,

unsigned int block,

char *s,

unsigned int size_s); // длина строки s

Входные параметры:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| columnType | \- тип колонки SPC_CLM_FORMAT...SPC_CLM_USER, |
| ispoln | \- номер исполнения данного типа, |
| block | \- номер блока исполнений, начиная с 0 (если количество исполнений меньше количества исполнений в бланке спецификации), |
| s | \- указатель на строку, в которую требуется положить полученный текст, |
| size_s | длина строки s. |
  
[Типы колонок спецификации...](ctypes.md)

Выходные параметры:

|  | строка с текстом из колонки. |
| --- | --- |
  
Возвращаемое значение:

| 0 | \- в случае успешного завершения, |
| --- | --- |
| количество символов | \- если длина строки оказалась меньше требуемой size_s, |
| -1 | в случае ошибки. |
  
Примечание:

1\. Для групповой спецификации 2.113-75 число исполнений меньше 10.

2\. При использовании Unicode следует использовать функцию [ksGetSpcObjectColumnTextW](ksgetspcobjectcolumntextw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |