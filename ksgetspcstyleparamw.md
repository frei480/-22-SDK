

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcStyleParamW - Получить параметры указанного стиля спецификации из заданной библиотеки (Unicode) | Scroll [ [ [ ](ksgetspctablecolumn.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcStyleParam](ksspecification_ksgetspcstyleparam.md).

Синтаксис:

int LIB_FUNK ksGetSpcStyleParamW (LPWSTR nameLib,

unsigned int numb,

void * par,

unsigned int size,

int tPar);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификаций (NULL - параметры берутся у текущего документа), |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| tPar | \- тип возвращаемых параметров. |
  
Выходной параметр:

| par | \- структура параметров стиля спецификации, |
| --- | --- |
| size | \- размер структуры параметров. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если tPar =ALLPARAM, то заполняется структура параметров стиля спецификации [SpcStyleParam...](structspcstyleparam.md).

2\. Если tPar = SPC_TUNING_PARAM, то заполняется заполняется структура параметров настроек спецификации [SpcTuningStyleParam...](structspctuningstyleparam.md).

3\. При использовании ANSI следует использовать функцию [ksGetSpcStyleParam](ksgetspcstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |