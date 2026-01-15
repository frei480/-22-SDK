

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetLibraryTreeStruct - Получить структуру дерева библиотеки документов и библиотеки атрибутов | Scroll [ [ [ ](kompasobject_ksgetobjectsfilter3d.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetlibrarystylesarray.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании экспортных функций [ksGetLibraryTreeStruct](ksgetlibrarytreestruct.md).

Синтаксис Automation:

BOOL ksGetLibraryTreeStruct (BSTR libName, LPDISPATCH root);

Входной параметр:

| libName | \- полное имя файла библиотеки моделей, фрагментов, атрибутов, |
| --- | --- |
| root | \- указатель на интерфейс [ksTreeNodeParam](kstreenodeparam.md) параметров корневого узла дерева. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |