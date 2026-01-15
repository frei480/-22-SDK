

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров атрибутов ](bk1733500.md) LibraryAttrTypeParamW - Структура параметров для типа атрибута в библиотеке типов атрибутов (Unicode) | Scroll [ [ [ ](bk1838215.md "К следующему разделу")](bk1733500.md "На уровень выше")](structlibraryattrtypeparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksLibraryAttrTypeParam](kslibraryattrtypeparam.md).

| wchar_t | name [MAX_TEXT_LENGTH] | имя типа атрибута, |
| --- | --- | --- |
| double | typeId | номер типа атрибута в библиотеке/ |
  
Примечание:

1\. Параметры структуры могут быть получены с помощью метода [ksGetLibraryAttrTypesArray](ksgetlibraryattrtypesarray.md).

2\. Уникальный номер типа атрибута typeid может быть получен с помощью функции [GetAttrKeysInfo](getattrkeysinfo.md). Тип атрибута должен быть предварительно создан, например, с помощью функции [ksCreateAttrType](kscreateattrtype.md).

3\. При использовании ANSI следует использовать структуру параметров [LibraryAttrTypeParam](structlibraryattrtypeparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |