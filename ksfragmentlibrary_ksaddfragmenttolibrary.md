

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека фрагментов (Интерфейс ksFragmentLibrary) ](ksfragmentlibrary.md) > [ksFragmentLibrary - методы ](ksfragmentlibrary_methods.md) ksAddFragmentToLibrary - Добавить фрагмент в библиотеку | Scroll [ [ [ ](ksfragmentlibrary_kscheckfragmentlibrary.md "К следующему разделу")](ksfragmentlibrary_methods.md "На уровень выше")](ksfragmentlibrary_methods.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ksfragmentlibrary.md)

Аналог данного метода при использовании API экспортных функций - [ksAddFragmentToLibrary](ksaddfragmenttolibrary.md).

Синтаксис Automation:

long ksAddFragmentToLibrary (BSTR libName,

BSTR frwName);

Входные параметры:

| libName | \- имя фрагмента в библиотеке, |
| --- | --- |
| libFile | \- имя файла фрагмента. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Допускается задание имени фрагмента следующего вида: "c:\gr\lib1.lfr|детали|литье|фланец",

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