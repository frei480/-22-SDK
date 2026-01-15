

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Коллекция документов ](ap2013730.md) > [Интерфейс IDocuments ](idocuments.md) > [IDocuments - методы ](idocuments_methods.md) GetLoadCombinations - Получить массив типов загрузки в виде массива SAFEARRAY BSTR - (VT_ARRAY | VT_BSTR) | Scroll [ [ [ ](idocuments_getloadcombinationsparam.md "К следующему разделу")](idocuments_methods.md "На уровень выше")](idocuments_getembodimentstree.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocuments.md)

Синтаксис Automation:

VARIANT GetLoadCombinations (LPCTSTR PathName, long * CurrentIndex);

Синтаксис COM:

HRESULT GetLoadCombinations([in] BSTR PathName, [out] long * CurrentIndex, [out, retval] VARIANT * Value );

Входные параметры:

| PathName | \- полное имя файла документа, состоящее из пути, имени и расширения файла. |
| --- | --- |
  
Выходные параметры:

| CurrentIndex | \- текущий индекс типа загрузки, по которому загружается документ по умолчанию. |
| --- | --- |
  
Возвращаемое значение:

| тип значения VARIANT - массив типов загрузки в виде массива SAFEARRAY BSTR - (VT_ARRAY | VT_BSTR) |  |
| --- | --- |
  
Примечание:

Метод позволяет получить массив типов загрузки документа до открытия документа.

Метод в настоящее время используется только для сборки 3D. У сборки 3D есть три умолчательных способа загрузки, индексы которых соответствуют перечислению [ksLoadStateEnum](ksloadstateenum.md):

| Полная | 0 | \- полная загрузка, |
| --- | --- | --- |
| Пустая | 1 | \- все компоненты не загружены, |
| Упрощенная | 2 | \- все компоненты загружены частично. |
  
Кроме этого, могут быть еще и пользовательские типы загрузки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |