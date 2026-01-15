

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IProcedure ](iprocedure.md) > [IProcedure - методы ](iprocedure_methods.md) Execute - Выполнить команду | Scroll [ [ [ ](iinsert.md "К следующему разделу")](iprocedure_methods.md "На уровень выше")](iprocedure_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocedure.md)

Синтаксис Automation:

BOOL Execute (LPDISPATCH external, BOOL post);

Синтаксис COM:

HRESULT Execute([in] LPDISPATCH external,

[in] VARIANT_BOOL post,

[out, retval] VARIANT_BOOL* pVal);

Входные параметры:

| external | \- интерфейс для обмена данными между библиотекой, вызвавшей Execute, и библиотекой, в которой реализована команда. Интерфейс определен разработчиком библиотек. Может быть NULL, |
| --- | --- |
| post | \- TRUE - отложенное выполнение. |
  
Возвращаемое значение:

| TRUE | \- команда выполнена, |
| --- | --- |
| FALSE | \- команда не выполнена. |
  
Примечание:

Метод позволяет выполнить команду прикладной библиотеки. При этом проверяется лицензионная защита и может быть передан пользовательский интерфейс для обмена данными между библиотеками. Выполнение команды может быть отложенное или немедленное.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |