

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IParts7 ](iparts7.md) > [IParts7 - методы ](iparts7_methods.md) AddFromFile - Добавить существующий компонент из файла или из библиотеки моделей в документ и в коллекцию | Scroll [ [ [ ](iparts7_createdocument.md "К следующему разделу")](iparts7_methods.md "На уровень выше")](iparts7_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparts7.md)

Синтаксис Automation:

LPDISPATCH AddFromFile (LPCTSTR FileName, BOOL ExternalFile, BOOL Redraw);

Синтаксис COM:

HRESULT AddFromFile ([in] BSTR FileName, [in, defaultvalue(FALSE)] VARIANT_BOOL ExternalFile, [in, defaultvalue(TRUE)] VARIANT_BOOL Redraw, [out, retval] IPart7 ** Result);

Входные параметры:

| FileName | \- имя файла, из которого будет вставлен компонент, |
| --- | --- |
| ExternalFile | \- признак сохранения связи с файлом-источником: TRUE - вставка со ссылкой на внешний файл, FALSE - вставка "телом", (без сохранения ссылки на источник), |
| Redraw | \- признак перестроения документа после вставки компонента: TRUE - перестроить документ, FALSE - не перестраивать. |
  
Возвращаемое значение:

| указатель на интерфейс [IPart7](ipart7.md) | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечания:

При вставке из файла указывается полный путь к файлу. При вставке из библиотеки моделей указывается полный путь к файлу библиотеки и путь внутри библиотеки моделей, например, "C:\\\standard.l3d|Крепежные элементы|Болты|Болт_1".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |