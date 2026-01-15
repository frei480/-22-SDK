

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcSectionName - Получить название раздела спецификации, которому принадлежит указанный объект спецификации | Scroll [ [ [ ](ksgetspcsectionnamew.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcpropertyfill.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetspcsectionname_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcSectionName](ksspecification_ksgetspcsectionname.md).

Синтаксис:

int ksGetSpcSectionName (reference spcObj, char* name, int size);

Входной параметр:

| spcObj | \- указатель на объект спецификации. |
| --- | --- |
  
Выходные параметры:

| name | \- буфер для имени раздела, |
| --- | --- |
| size | \- размер буфера. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [ksGetSpcSectionNameW](ksgetspcsectionnamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |