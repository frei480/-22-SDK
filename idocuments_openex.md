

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Коллекция документов ](ap2013730.md) > [Интерфейс IDocuments ](idocuments.md) > [IDocuments - методы ](idocuments_methods.md) OpenEx - Открыть документ | Scroll [ [ [ ](ap1713366.md "К следующему разделу")](idocuments_methods.md "На уровень выше")](idocuments_opendocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocuments.md)

Синтаксис Automation:

LPDISPATCH OpenEx (LPCTSTR PathName, BOOL Visible, BOOL ReadOnly, VARIANT LoadCombinationIndex);

Синтаксис COM:

HRESULT OpenEx([in] BSTR PathName, [in, defaultvalue(TRUE)] VARIANT_BOOL Visible, [in, defaultvalue(FALSE)] VARIANT_BOOL ReadOnly, [in]VARIANT LoadCombinationIndex, [out, retval] IKompasDocument** Result);

Входные параметры:

| PathName | \- полное имя файла документа, состоящее из пути, имени и расширения файла, |
| --- | --- |
| Visible | \- видимость документа: TRUE создавать документ в видимом режиме, FALSE в невидимом, |
| ReadOnly | \- TRUE - открыть документ только для чтения, |
| LoadCombinationIndex | \- тип VARIANT - индекс загружаемого набора или имя набора. |
  
Возвращаемое значение:

| указатель на интерфейс [IKompasDocument](ikompasdocument.md) | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

1\. Открывает существующий документ и добавляет его в коллекцию.

2\. Для сборки 3D можно задать индекс набора для загрузки. Для других типов документов индекс загружаемого набора игнорируется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |