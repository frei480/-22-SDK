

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibrary ](ilibrary.md) > [ILibrary - методы ](ilibrary_methods.md) > [Интерфейс IInsertsLibrary ](iinsertslibrary.md) > [IInsertsLibrary - методы ](iinsertslibrary_methods.md) SetActiveFolder - Установить активную папку в окне библиотеки элементов (документов) | Scroll [ [ [ ](iprocedureslibrary.md "К следующему разделу")](iinsertslibrary_methods.md "На уровень выше")](iinsertslibrary_removefolder.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](iinsertslibrary.md)

Синтаксис Automation:

BOOL SetActiveFolder (BSTR PathFolder, BOOL LastIsFile, BOOL HaveLibName);

Синтаксис COM:

HRESULT SetActiveFolder ([in] BSTR PathFolder,

VARIANT_BOOL LastIsFile,

VARIANT_BOOL HaveLibName,

[out, retval] VARIANT_BOOL * pVal);

Входные параметры:

| PathFolder | \- путь к папке, |
| --- | --- |
| LastIsFile | TRUE - в пути имеется имя файла документа, |
| HaveLibName(BOOL) | \- TRUE - в пути имеется имя библиотеки. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет установить активную папку в окне библиотеки документов. Путь к папке может содержать или не содержать имя библиотеки и имя документа. Имя библиотеки, имя папки и имя документа разделяются символом "|". Если папка является вложенной, т. е. находится внутри другой папки, названия папок в пути отделяются символом "|".

Пример. Библиотека с именем 111, содержит папку с именем ddd, в которой находится файл с именем fragment. Путь к этому файлу должен быть задан следующим образом: 111|ddd|fragment.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |