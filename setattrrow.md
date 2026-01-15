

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) SetAttrRow - Установить строку табличного атрибута | Scroll [ [ [ ](setattrtype.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](moveattriterator.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getattrvalue_setattrvalue_getattrrow_setattrrow_example.md)

Замечание. Функция устарела, вместо неё использовать [ksSetAttrRow](kssetattrrow.md).

Синтаксис:

int SetAttrRow (reference pAttr,

unsigned int rowNumb,

unsigned char *flagVisible,

void *value,

unsigned int size,

char * password);

Входные параметры:

| pAttr | \- указатель на атрибут, |
| --- | --- |
| rowNumb | \- номер строки, |
| flagVisible | \- указатель на массив флагов видимости ячеек строки, |
| value | \- указатель на область памяти, откуда копируются данные, |
| size | \- размер выделенной под value памяти, |
| password | \- пароль атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Тип данных, которые находятся в области памяти с указателем value, описывается структурой параметров [ColumnInfo](structcolumninfo.md) для каждой колонки атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |