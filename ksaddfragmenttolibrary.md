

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Библитеки фрагментов ](frag_libs_fncts.md) ksAddFragmentToLibrary - Добавить фрагмент в библиотеку фрагментов | Scroll [ [ [ ](ksaddfragmenttolibraryw.md "К следующему разделу")](frag_libs_fncts.md "На уровень выше")](frag_libs_fncts.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Пример...](ksaddfragmenttolibrary_example.md)

Аналог данной функции при использовании Automation - метод [ksFragmentLibrary::ksAddFragmentToLibrary](ksfragmentlibrary_ksaddfragmenttolibrary.md)

Синтаксис:

int ksAddFragmentToLibrary (char * libName, char * frwName);

Входные параметры:

| libName | \- имя фрагмента в библиотеке, |
| --- | --- |
| frwName | \- имя файла фрагмента. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Допускается задание имени фрагмента следующего вида: "c:\gr\lib1.lfr|детали|литье|фланец", где:

– c:\gr\lib1.lfr - имя файла библиотеки фрагментов,

– |детали|литье| - разделы, подразделы внутри библиотеки фрагментов,

– фланец - имя фрагмента.

2\. При использовании Unicode следует использовать функцию [ksAddFragmentToLibraryW](ksaddfragmenttolibraryw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |