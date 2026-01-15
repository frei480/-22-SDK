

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyReplaceList ](ipropertyreplacelist.md) > [IPropertyReplaceList - методы ](ipropertyreplacelist_methods.md) AddItem - Добавить найденный фрагмент текста | Scroll [ [ [ ](ipropertyreplacelist_clear.md "К следующему разделу")](ipropertyreplacelist_methods.md "На уровень выше")](ipropertyreplacelist_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyreplacelist.md)

Синтаксис Automation:

BOOL AddItem( LPDISPATCH Document, BSTR Text, BSTR FindText, long StartIndex, BOOL ReadOnly );

Синтаксис COM:

HRESULT AddItem( IDocumentFrame * Document, BSTR Text, BSTR FindText, long StartIndex, BOOL ReadOnly, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Document | \- указатель на интерфейс окна документа [IDocumentFrame](idocumentframe.md), |
| --- | --- |
| Text | \- полный текст, |
| FindText | \- найденный текст, |
| StartIndex | \- позиция найденного текста в полном тексте, |
| ReadOnly | \- признак недоступного для изменения документа. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |