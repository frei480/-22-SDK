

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) D3GetSpcObjForGeomWithLimit - Получить указатель на объект спецификации, подключенный к трехмерному компоненту (детали или подсборке) с ограничениями по номеру раздела и типу атрибута | Scroll [ [ [ ](d3spcincludepart.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](createspciteratorw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при при использовании Automation - метод [D3GetSpcObjForGeomWithLimit](ksspecification_d3getspcobjforgeomwithlimit.md).

Синтаксис:

long D3GetSpcObjForGeomWithLimit (BSTR nameLib,

long numb,

LPDISPATCH part,

short first,

short section,

double attrTypeNumb);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| part | \- указатель на интерфейс добавляемого компонента [ksPart](kspart.md), |
| first | \- 1 -первый объект, 0 - следующий объект, |
| section | \- номер раздела, в котором нужно найти объект (0 - номер не ограничивается), |
| attrTypeNumb | \- номер типа атрибута, для которого нужно найти объект (0 - номер не ограничивается). |
  
Возвращаемое значение:

|  | \- указатель на объект спецификации. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |