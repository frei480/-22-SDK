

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека фрагментов (Интерфейс ksFragmentLibrary) ](ksfragmentlibrary.md) > [ksFragmentLibrary - методы ](ksfragmentlibrary_methods.md) ksFragmentLibraryOperation - Открыть библиотеку фрагментов | Scroll [ [ [ ](kstreenodeparam.md "К следующему разделу")](ksfragmentlibrary_methods.md "На уровень выше")](ksfragmentlibrary_ksexistfragmentinlibrary.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ksfragmentlibrary.md)

Аналог данного метода при использовании API экспортных функций - [ksFragmentLibrary](ksfragmentlibrary_api.md).

Синтаксис Automation:

long ksFragmentLibraryOperation (LPCTSTR libName, long type);

Входные параметры:

| libName | \- имя файла библиотеки фрагментов, |
| --- | --- |
| type | \- тип действия. |
  
[Типы действий с библиотекой фрагментов...](endtype.md)

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

При выполнении операций типа -1, 0, 1, 4, 5 libName - полное имя файла библиотеки фрагментов.

При выполнении операций типа 2, 3 libName - полное имя файла библиотеки фрагментов + путь внутри библиотеки с именем редактируемого фрагмента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |