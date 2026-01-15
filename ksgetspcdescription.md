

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcDescription - Получить параметры описания спецификации для заданного документа | Scroll [ [ [ ](ksgetspcdescriptionw.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspccolumntypew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcdescription_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcDescription](ksspecification_ksgetspcdescription.md).

Синтаксис:

int ksGetSpcDescription (reference pDoc,

int index,

SpcDescrParam * param,

unsigned char* state);

Входной параметр:

| pDoc | \- указатель на документ, |
| --- | --- |
| index | \- индекс (номер) описания спецификации в документе. |
  
Выходные параметры:

| param | \- структура параметров описания спецификации, |
| --- | --- |
| state | \- состояние описания спецификации: TRUE - текущее, FALSE - не текущее. |
  
[Структура параметров описания спецификации...](structspcdescrparam.md).

Описание:

Функция возвращает параметры описания спецификации для указанного документа.

Примечание:

1\. Если index = -1, берется текущее описание. Для документа-спецификации параметр index не используется.

2\. При использовании Unicode следует использовать функцию [ksGetSpcDescriptionW](ksgetspcdescriptionw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |