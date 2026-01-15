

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека фрагментов (Интерфейс ksFragmentLibrary) ](ksfragmentlibrary.md) > [ksFragmentLibrary - методы ](ksfragmentlibrary_methods.md) ksExistFragmentInLibrary - Проверить наличие указанного фрагмента или раздела в библиотеке фрагментов | Scroll [ [ [ ](ksfragmentlibrary_ksfragmentlibraryoperation.md "К следующему разделу")](ksfragmentlibrary_methods.md "На уровень выше")](ksfragmentlibrary_kschoicefragmentfromlib.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragmentlibrary.md)

Аналог данного метода при использовании API экспортных функций - [ksExistFragmentInLibrary](ksexistfragmentinlibrary.md).

Синтаксис Automation:

long ksExistFragmentInLibrary (BSTR frwName);

Входной параметр:

| name | \- имя файла библиотеки моделей. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- указанный фрагмент или папка есть в библиотеке, |
| --- | --- |
| 0 | \- указанного фрагмента или папки нет, |
| -1 | \- нет указанной библиотеки. |
  
Примечание:

Допускается задание имени файла следующего вида: "c:\gr\lib1.lfr|детали|литье|фланец",

где

c:\gr\lib1.lfr - имя файла библиотеки фрагментов,

|детали|литье| - разделы, подразделы внутри библиотеки фрагментов,

фланец - имя фрагмента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |