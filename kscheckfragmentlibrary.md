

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Библитеки фрагментов ](frag_libs_fncts.md) ksCheckFragmentLibrary - Проверить, открыта ли библиотека фрагментов | Scroll [ [ [ ](kscheckfragmentlibraryw.md "К следующему разделу")](frag_libs_fncts.md "На уровень выше")](ksaddfragmenttolibraryw.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Пример...](kscheckfragmentlibrary_example.md)

Аналог данной функции при использовании Automation - метод [ksFragmentLibrary::ksCheckFragmentLibrary](ksfragmentlibrary_kscheckfragmentlibrary.md).

Синтаксис:

int ksCheckFragmentLibrary (char * libName, unsigned char possibleMessage);

Входные параметры:

| libName | \- имя файла библиотеки фрагментов, |
| --- | --- |
| possibleMessage | \- признак выдачи сообщения: \- 1 - сообщать, если библиотека уже открыта, \- 0 - не сообщать. |
  
Возвращаемое значение:

| 1 | \- если библиотека открыта, |
| --- | --- |
| 0 | \- если библиотека не открыта. |
  
Примечание.

При использовании Unicode следует использовать функцию[ ksCheckFragmentLibraryW](kscheckfragmentlibraryw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |