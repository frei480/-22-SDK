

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSetTuningSpcStyleParamW - Установить параметры настроек спецификации документа (Unicode) | Scroll [ [ [ ](ksspcchangevalue.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssettuningspcstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksSetTuningSpcStyleParam](ksspecification_kssettuningspcstyleparam.md).

Синтаксис:

int ksSetTuningSpcStyleParamW (reference pDoc,

int index,

SpcTuningStyleParamW * par);

Входные параметры:

| pDoc | \- указатель на документ, |
| --- | --- |
| index | \- индекс описания спецификации в документе, |
| par | \- структура параметров [SpcTuningStyleParamW](structspctuningstyleparamw.md). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если pDoc == 0, то изменяются параметры настроек для текущего документа;

2\. Если index == -1, то изменяются параметры настроек текущего описания спецификации;

3\. Для документа-спецификации настройки можно заменить всегда;

4\. Для графического документа настройки можно заменить в случае, если документ подключен к спецификации или включен режим "Спецификация на листе";

5\. Для документа-модели настройки можно заменить в случае, если документ подключен к спецификации.

6\. При использовании ANSI следует использовать функцию [ksSetTuningSpcStyleParam](kssettuningspcstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |