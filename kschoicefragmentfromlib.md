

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Библитеки фрагментов ](frag_libs_fncts.md) ksChoiceFragmentFromLib - Выбрать имя фрагмента, хранящегося в библиотеке фрагментов | Scroll [ [ [ ](kschoicefragmentfromlibw.md "К следующему разделу")](frag_libs_fncts.md "На уровень выше")](kscheckfragmentlibraryw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kschoicefragmentfromlib_example.md)

Аналог данной функции при использовании Automation - метод [ksFragmentLibrary::ksChoiceFragmentFromLib](ksfragmentlibrary_kschoicefragmentfromlib.md)

Синтаксис:

int ksChoiceFragmentFromLib (char * fileLibFrw,

char * nameFrw,

unsigned int size);

Входные параметры:

| fileLibFrw | \- полное имя библиотеки фрагментов, |
| --- | --- |
| size | \- размер буфера фрагмента. |
  
Выходные параметры:

| nameFrw | \- имя фрагмента. |
| --- | --- |
  
Возвращаемое значение:

| 3 | \- имя фрагмента, |
| --- | --- |
| 2 | \- имя папки, |
| 1 | \- корень библиотеки фрагментов, |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Библиотека фрагментов открывается в режиме диалога. Ее редактирование запрещено. Нажатие <Enter> \- выбор имени фрагмента. <Esc> \- отказ.

2\. При использовании Unicode следует использовать функцию [ksChoiceFragmentFromLibW](kschoicefragmentfromlibw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |