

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Библитеки фрагментов ](frag_libs_fncts.md) ksIsLibraryEnabledW - Проверить защиту библиотеки фрагментов и моделей (Unicode) | Scroll [ [ [ ](cm1732355.md "К следующему разделу")](frag_libs_fncts.md "На уровень выше")](ksislibraryenabled.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksIsLibraryEnabled](kompasobject_ksislibraryenabled.md).

Синтаксис:

int LIB_FUNC ksIsLibraryEnabledW (LPWSTR libName);

Входные параметры:

| libName | \- имя библиотеки либо полное, либо относительно папки LIBS. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- выполнять библиотеку можно, |
| --- | --- |
| 0 | \- выполнять библиотеку нельзя. |
  
Примечание:

Функция применима для прикладных библиотек (*.rtw), библиотек фрагментов (*.lfr), библиотек моделей (*.l3d).

При использовании ANSI следует использовать функцию [ksIsLibraryEnabled](ksislibraryenabled.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |