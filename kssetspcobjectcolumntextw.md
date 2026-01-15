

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSetSpcObjectColumnTextW - Установить текст колонки определенного типа заданного исполнения объекта спецификации (Unicode) | Scroll [ [ [ ](kssetspcobjectcolumntextalign.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssetspcobjectcolumntextex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksSetSpcObjectColumnText](ksspecification_kssetspcobjectcolumntext.md).

Синтаксис:

int ksSetSpcObjectColumnTextW (unsigned int columnType,

unsigned int ispoln,

unsigned int block,

LPWSTR s);

Входные параметры:

| columnType | \- тип колонки SPC_CLM_FORMAT...SPC_CLM_USER, |
| --- | --- |
| ispoln | \- номер исполнения данного типа, |
| block | \- номер блока исполнений, начиная с 0 (если количество исполнений меньше количества исполнений в бланке спецификации), |
| s | \- строка, из которой нужно взять текст. |
  
[Типы колонок спецификации...](ctypes.md)

Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Для групповой спецификации 2.113-75 число исполнений меньше 10.

2\. Функция работает в режиме создания нового или редактирования существующего объекта спецификации

[ksSpcObjectCreate](ksspcobjectcreate.md) или [ksSpcObjectEdit](ksspcobjectedit.md) (Unicode)

//...

//ksSetSpcObjectColumnTextW(...);

//...

// reference spsObj = ksSpcObjectEnd();

3\. При использовании ANSI следует использовать функцию [ksSetSpcObjectColumnText](kssetspcobjectcolumntext.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |