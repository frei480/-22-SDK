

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) GetAttrValue - Получить значение атрибута | Scroll [ [ [ ](getsizeattrrow.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](getattrtype.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getattrvalue_setattrvalue_getattrrow_setattrrow_example.md)

Замечание. Функция устарела, вместо нее использовать [ksGetAttrValue](ksgetattrvalue.md).

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksGetAttrValue](ksattributeobject_ksgetattrvalue.md).

Синтаксис:

int GetAttrValue (reference pAttr,

unsigned int rowNumb,

unsigned int columnNumb,

unsigned char *flagVisible,

void *value, unsigned int size);

Входные параметры:

| pAttr | \- указатель на атрибут, |
| --- | --- |
| rowNumb | \- номер строки, |
| columnNumb | \- номер колонки, |
| flagVisible | \- указатель на массив флагов видимости ячеек строки, |
| size | \- размер выделенной под value памяти. |
  
Выходной параметр:

| value | \- указатель на область памяти, куда копируются значения. |
| --- | --- |
  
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