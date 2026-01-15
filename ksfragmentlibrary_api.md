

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Библитеки фрагментов ](frag_libs_fncts.md) ksFragmentLibrary - Открыть библиотеку фрагментов | Scroll [ [ [ ](ksfragmentlibrary_apiw.md "К следующему разделу")](frag_libs_fncts.md "На уровень выше")](ksexistfragmentinlibraryw.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Пример...](ksfragmentlibrary_example.md)

Аналог данной функции при использовании Automation - метод [ksFragmentLibrary::ksFragmentLibraryOperation](ksfragmentlibrary_ksfragmentlibraryoperation.md).

Синтаксис:

int ksFragmentLibrary (char * libName, int type);

Входные параметры:

| libName | \- имя файла библиотеки фрагментов, |
| --- | --- |
| type | \- [тип действия с библиотекой фрагментов](endtype.md). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. При выполнении операций типа -1, 0, 1, 4, 5 libName - полное имя файла библиотеки фрагментов.

При выполнении операций типа 2, 3 libName - полное имя файла библиотеки фрагментов путь внутри библиотеки с именем редактируемого фрагмента.

2\. При использовании Unicode следует использовать функцию [ksFragmentLibraryW](ksfragmentlibrary_apiw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |