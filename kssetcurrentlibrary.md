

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) ksSetCurrentLibrary - Установить текущую библиотеку | Scroll [ [ [ ](kssetcurrentlibraryw.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](ksopenhelpfilew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssetcurrentlibrary_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksConvertLangMenu](kompasobject_ksconvertlangmenu.md).

Синтаксис:

int ksSetCurrentLibrary (char * libname, long hModule);

Входные параметры:

| libname | \- имя библиотеки, |
| --- | --- |
| hModule | \- идентификатор модуля Dll библиотеки. |
  
Возвращаемое значение:

| 1 | \- библиотека стала текущей, |
| --- | --- |
| 0 | \- в случае ошибки. |
  
Примечание:

1\. Назначить библиотеку текущей можно либо по идентификатору модуля Dll библиотеки, либо по имени библиотеки.

2\. Данный метод следует использовать осторожно, иначе можно нарушить последовательность выполнения библиотек.

3\. Метод может быть применен к подключенной библиотеке.

4\. Метод позволяет остановить режим SystemControlStart, запущенный не из выполняемой (текущей) библиотеки.

5\. При использовании Unicode следует использовать функцию [ksSetCurrentLibraryW](kssetcurrentlibraryw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |