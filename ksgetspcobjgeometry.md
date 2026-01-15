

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjGeometry - Получить деталь или подсборку, подключенную к объекту спецификации | Scroll [ [ [ ](ksgetspcobjgeometryex.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjforgeomwithlimitw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjGeometry](ksspecification_ksgetspcobjgeometry.md).

Синтаксис:

reference ksGetSpcObjGeometry (reference spcObj);

Входные параметры:

| spcObj | \- указатель на объект спецификации. |
| --- | --- |
  
Возвращаемое значение:

| указатель на группу | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае если геометрия не подключена или в случае ошибки. |
  
Примечания:

Функция устарела, рекомендуется вместо нее использовать функцию [ksGetSpcObjGeometryEx](ksgetspcobjgeometryex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |