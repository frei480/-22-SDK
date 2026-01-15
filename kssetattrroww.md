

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ksSetAttrRowW - Установить строку атрибута (Unicode) | Scroll [ [ [ ](kssetattrtype.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](kssetattrrow.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksSetAttrRow](ksattributeobject_kssetattrrow.md).

Синтаксис:

int ksSetAttrRowW (reference pAttr,

unsigned int rowNumb,

unsigned char *flagVisible,

unsigned char *columnKeys,

void *value,

unsigned int size,

char *password);

Входные параметры:

| pAttr | \- указатель на атрибут, |
| --- | --- |
| rowNumb | \- номер строки, |
| flagVisible | \- указатель на массив флагов видимости ячеек строки, |
| columnKeys | \- указатель на массив ключей ячеек строки, |
| value | \- указатель на область памяти, откуда копируются данные, |
| Size | \- размер выделенной под value памяти, |
| password | \- пароль атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Смотрите также:

[ksLtVariant](ksltvariant.md)

Примечание:

1\. Указатель на атрибут reference pAttr может быть получен следующими способами:

– с помощью функций итератора [CreateAttrIterator](createattriterator.md), [MoveAttrIterator](moveattriterator.md),

– с помощью функций создания атрибутов [ksCreateAttr](kscreateattr.md) или выбора атрибутов [ChoiceAttr](choiceattr.md).

2\. Перед использованием указателя flagVisible должен быть выделен буфер памяти, и его адрес присвоен переменной flagVisible.

3\. Перед использованием указателя value должен быть выделен буфер памяти, например, char buffer[MAX_TEXT_LENGTH], и его адрес присвоен переменной value.

4\. Тип данных, которые находятся в области памяти с указателем value, описывается структурой параметров [ColumnInfoW](structcolumninfow.md) для каждой колонки атрибута.

5\. При использовании ANSI следует использовать функцию [ksSetAttrRow](kssetattrrow.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |