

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ksGetAttrRowW - Получить строку атрибута (Unicode) | Scroll [ [ [ ](ksgetattrtype.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](ksgetattrrow.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation - метод [ksAttributeObject::ksGetAttrRow](ksattributeobject_ksgetattrrow.md).

Синтаксис:

int ksGetAttrRowW (reference pAttr,

unsigned int rowNumb,

unsigned char * flagVisible,

unsigned char * columnKeys,

void * value,

unsigned int size );

Входные параметры:

| pAttr | \- указатель на атрибут, |
| --- | --- |
| rowNumb | \- номер строки, |
| size | \- размер выделенной под value памяти. |
  
Выходной параметр:

| value | \- указатель на область памяти, куда копируются значения, |
| --- | --- |
| flagVisible | \- указатель на массив флагов видимости ячеек строки, |
| columnKeys | \- указатель на массив ключей ячеек строки. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Указатель на атрибут reference pAttr может быть получен следующими способами:

– с помощью функций итератора [CreateAttrIterator](createattriterator.md), [MoveAttrIterator](moveattriterator.md),

– с помощью функций создания атрибутов [ksCreateAttr](kscreateattr.md) или выбора атрибутов [ChoiceAttr](choiceattr.md).

2\. Перед использованием указателя flagVisible должен быть выделен буфер памяти, например, char buffer[MAX_TEXT_LENGTH], и его адрес присвоен переменной flagVisible.

3\. Перед использованием указателя columnKeys должен быть выделен буфер памяти, и его адрес присвоен переменной columnKeys.

4\. Перед использованием указателя value должен быть выделен буфер памяти, например, char buffer[MAX_TEXT_LENGTH], и его адрес присвоен переменной value.

5\. Для получения размера данных ячейки атрибута может быть использована функция [ksGetSizeAttrValue](ksgetsizeattrvalue.md).

6\. При использовании ANSI следует использовать функцию [ksGetAttrRow](ksgetattrrow.md).

7\. Тип данных, которые находятся в области памяти с указателем value, описывается структурой параметров [ColumnInfoW](structcolumninfow.md) для каждой колонки атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |