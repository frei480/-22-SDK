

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksAddSpcDescription - Добавить описание спецификации в графический документ | Scroll [ [ [ ](ksaddspcdescriptionw.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](d3spcincludepart.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcdescription_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksAddSpcDescription.](ksspecification_ksaddspcdescription.md)

Синтаксис:

int ksAddSpcDescription (reference pDoc,

SpcDescrParam* param);

Входной параметр:

| pDoc | \- указатель на документ, |
| --- | --- |
| param | \- параметры описания спецификации. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Структура параметров описания спецификации...](structspcdescrparam.md).

Примечание.

При использовании Unicode следует использовать функцию [ksAddSpcDescriptionW](ksaddspcdescriptionw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |