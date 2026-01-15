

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSetSpcDescriptionW - Установить параметры описания спецификации по индексу для указанного документа (Unicode) | Scroll [ [ [ ](kssetspcobjectattributenumber.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssetspcdescription.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksSetSpcDescription](ksspecification_kssetspcdescription.md).

Синтаксис:

int ksSetSpcDescriptionW (reference pDoc,

int index,

SpcDescrParamW* param,

unsigned char state);

Входные параметры:

| pDoc | \- указатель на документ, |
| --- | --- |
| index | \- индекс (номер) описания спецификации в документе (-1 - текущее описание), |
| param | \- указатель на параметры описания спецификации, |
| state | \- состояние описания спецификации: TRUE - текущее, FALSE - не текущее. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Структура параметров описания спецификации...](structspcdescrparam.md).

Примечания:

1\. Метод изменяет параметры описания спецификации и/или делает его активным, если state = TRUE.

2\. Если param = NULL - меняется только состояние.

3\. Для документа-спецификации параметр index не используется.

4\. При использовании ANSI следует использовать функцию [ksSetSpcDescription](kssetspcdescription.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |