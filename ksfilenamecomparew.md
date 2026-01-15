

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksFileNameCompareW - Сравнить имена файлов (Unicode) | Scroll [ [ [ ](ksgetcurrentdocument.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksfilenamecompare.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksFileNameCompareW( LPWSTR fileName1, LPWSTR fileName2 );

Входные параметры:

| fileName1, fileName2 | \- сравниваемые имена файлов. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- имена не совпадают, |
| --- | --- |
| 0 | \- имена совпадают. |
  
Примечание.

При использовании ANSI следует использовать функцию [ksFileNameCompare](ksfilenamecompare.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |