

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Библитеки фрагментов ](frag_libs_fncts.md) ksExistFragmentInLibraryW - Проверить наличие указанного фрагмента или раздела в библиотеке фрагментов (Unicode) | Scroll [ [ [ ](ksfragmentlibrary_api.md "К следующему разделу")](frag_libs_fncts.md "На уровень выше")](ksexistfragmentinlibrary.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksexistfragmentinlibrary_example.md)

Аналог данной функции при использовании Automation - метод [ksFragmentLibrary::ksExistFragmentInLibrary](ksfragmentlibrary_ksexistfragmentinlibrary.md).

Синтаксис:

int LIB_FUNC ksExistFragmentInLibraryW (LPWSTR frwName);

Входной параметр:

| frwName | \- имя фрагмента. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- указанный фрагмент или папка есть в библиотеке, |
| --- | --- |
| 0 | \- указанного фрагмента или папки нет, |
| -1 | \- нет указанной библиотеки. |
  
Примечание:

Пример формирования имени фрагмента:

– "c:\\_f\gr\lib1.lfr|детали|литье|фланец", где

– c:\\_f\gr\lib1.lfr - имя файла библиотеки фрагментов,

– |детали|литье|- разделы, подразделы внутри библиотеки,

– фланец - имя фрагмента или имя подраздела).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |