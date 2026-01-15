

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) GetRightFileNameW - Получить действительное имя файла (Unicode) | Scroll [ [ [ ](ksselectd3model.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](getrightfilename.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

unsigned int LIB_FUNC GetRightFileNameW (LPWSTR fileName, unsigned int sizeBuf);

Входные параметры:

| fileName | \- буфер для имени файла, |
| --- | --- |
| sizeBuf | \- размер буфера для имени файла. |
  
Возвращаемое значение:

| длина имени файла | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание.

При использовании ANSI следует использовать функцию [GetRightFileName](getrightfilename.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |