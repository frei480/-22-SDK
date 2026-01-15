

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) ksGetLibraryTreeStructW - Получить структуру дерева библиотеки документов и библиотеки атрибутов (Unicode) | Scroll [ [ [ ](ksgetsystemcontrolstartresult.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](ksgetlibrarytreestruct.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGetLibraryTreeStruct](kompasobject_ksgetlibrarytreestruct.md).

Синтаксис:

int LIB_FUNC ksGetLibraryTreeStructW (LPWSTR libName, TreeNodeParam * root);

Входные параметры:

| libName | \- полное имя файла библиотеки моделей, фрагментов, атрибутов, |
| --- | --- |
| root | \- заполняется параметрами корня дерева. |
  
Возвращаемое значение:

| 0 | \- в случае неудачи. |
| --- | --- |
  
Примечание.

При использовании ANSI следует использовать функцию [ksGetLibraryTreeStruct](ksgetlibrarytreestruct.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |