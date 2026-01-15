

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


| [KGAX - ActiveX компонент](kgax.md) > [Интерфейсы](co1725258.md) > [Интерфейс _DKGAX ](_dkgax.md) > [Интерфейс _DKGAX - методы ](_dkgax_methods.md) RemoveDocumentByIndex - Закрыть документ с указанным индексом | Scroll [ [ [ ](_dkgax_activatedocumentbyindex.md "К следующему разделу")](_dkgax_methods.md "На уровень выше")](_dkgax_addnewemptydocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](_dkgax.md)

Синтаксис:

VARIANT_BOOL RemoveDocumentByIndex ([in]long index);

Входные параметры:

| index | \- индекс документа. |
| --- | --- |
  
Примечание:

1\. Перед закрытием документа должны быть освобождены все интерфейсы, захваченные на данном документе.

2\. После применения метода индексы документов, открытых после данного документа, уменьшаются на 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |