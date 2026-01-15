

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) ksOpenHelpFileW - Открыть файл справки (Unicode) | Scroll [ [ [ ](kssetcurrentlibrary.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](ksopenhelpfile.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksOpenHelpFile](kompasobject_ksopenhelpfile.md)

Синтаксис:

void LIB_FUNC ksOpenHelpFileW (LPWSTR file, unsigned int command, unsigned int id);

Входные параметры:

| file | \- полное имя файла Справки, |
| --- | --- |
| command | \- тип Справки (контекстная, по команде и т.д.), |
| id | \- идентификатор страницы справки. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Синтаксис соответствует::WinHelp.

2\. Функция открывает файл Справки КОМПАС.

3\. При закрытии системы окно Справки закроется автоматически.

4\. При использовании ANSI следует использовать функцию [ksOpenHelpFile](ksopenhelpfile.md).

Примечание:

Функция обнуляет результат работы библиотеки, если ошибка не фатальная.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |