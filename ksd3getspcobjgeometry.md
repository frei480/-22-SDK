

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksD3GetSpcObjGeometry - Получить деталь или подсборку, подключенную к объекту спецификации | Scroll [ [ [ ](ksdeletespcdescription.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksaddspcdescriptionw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при при использовании Automation - метод [ksD3GetSpcObjGeometry](ksspecification_d3getspcobjgeometry.md).

Синтаксис:

LPDISPATCH D3GetSpcObjGeometry (long spcObj);

Входные параметры:

| spcObj | \- указатель на объект спецификации. |
| --- | --- |
  
Возвращаемое значение:

| Указатель на интерфейс [ksPart](kspart.md) | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- если деталь не подключена или в случае ошибки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |