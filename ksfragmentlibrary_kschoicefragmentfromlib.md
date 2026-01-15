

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека фрагментов (Интерфейс ksFragmentLibrary) ](ksfragmentlibrary.md) > [ksFragmentLibrary - методы ](ksfragmentlibrary_methods.md) ksChoiceFragmentFromLib - Выбрать имя фрагмента или папки в библиотеке фрагментов | Scroll [ [ [ ](ksfragmentlibrary_ksexistfragmentinlibrary.md "К следующему разделу")](ksfragmentlibrary_methods.md "На уровень выше")](ksfragmentlibrary_kscheckfragmentlibrary.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragmentlibrary.md)

Аналог данного метода при использовании API экспортных функций -[ ksChoiceFragmentFromLib](kschoicefragmentfromlib.md).

Синтаксис Automation:

BSTR ksChoiceFragmentFromLib (BSTR frwLibFile,

long* type);

Входные параметры:

| frwLibFile | \- имя файла библиотеки фрагментов, |
| --- | --- |
| type | \- тип возвращаемого значения: 3 - имя фрагмента, 2 - имя папки, 1- корень библиотеки фрагментов, 0 - ошибка. |
  
Возвращаемое значение:

|  | имя фрагмента. |
| --- | --- |
  
Примечание:

Библиотека фрагментов открывается в режиме диалога.

Ее редактирование запрещено.

Enter - выбор имени фрагмента. Esc - отказ.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |