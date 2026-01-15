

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSetSpcSheetSB - Установить динамический массив листов сборочного чертежа, подключенных к спецификации | Scroll [ [ [ ](kssettuningspcstyleparam.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssetspcpropertyfill.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetspcsheetsb_kssetspcsheetsb_example.md)

Аналог данной функции при использовании Automation - метод [ksSpcDocument::ksSetSpcSheetSB](ksspcdocument_kssetspcsheetsb.md).

Синтаксис:

int ksSetSpcSheetSB (reference spcDoc, reference arr);

Входной параметр:

| spcDoc | \- указатель на спецификацию, |
| --- | --- |
| arr | \- указатель на динамический массив типа CHAR_STR_ARR или CHAR_STR_ARR_W. |
  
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