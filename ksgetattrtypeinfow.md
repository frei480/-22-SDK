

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ksGetAttrTypeInfoW - Выдать информацию о типе атрибута (Unicode) | Scroll [ [ [ ](ksgetattrvalue.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](ksgetattrtypeinfo.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksGetAttrТypeInfoW(reference pAttr,

double * numb,

LPWSTR attrTypeName,

unsigned int attrTypeNameSize,

LPWSTR * attrTypeFileName,

unsigned int attrTypeFileNameSize,

LPWSTR * attrTypePathInFile,

unsigned int attrTypePathInFileSize);

Входные параметры:

| pAttr | \- указатель на атрибут, |
| --- | --- |
| attrTypeNameSize | \- размер буферa имени типа атрибута, |
| attrTypeFileNameSize | \- размер буферa имени файла с описанием типа атрибута, |
| attrTypePathInFileSize | \- размер буферa для пути к описанию типа атрибута внутри библиотеки типов. |
  
Выходные параметры:

| numb | \- номер типа атрибута, |
| --- | --- |
| attrTypeName | \- имя типа атрибута, |
| attrTypeFileName | \- имя файла, в котором описан тип атрибута, |
| attrTypePathInFile | \- путь к описанию типа атрибута внутри библиотеки типов. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Если присылается NULL, соответствующее поле не заполняется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |