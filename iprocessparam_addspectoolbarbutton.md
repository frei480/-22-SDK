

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProcessParam ](iprocessparam.md) > [IProcessParam - методы ](iprocessparam_methods.md) AddSpecToolbarButton - Добавить кнопку в спецпанель | Scroll [ [ [ ](iprocessparam_clearspectoolbar.md "К следующему разделу")](iprocessparam_methods.md "На уровень выше")](iprocessparam_addsetupmenucommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocessparam.md)

Синтаксис Automation:

BOOL AddSpecToolbarButton( long BtnID, VARIANT Bmp, BSTR Tips, BSTR IconFont );

Синтаксис COM:

HRESULT AddSpecToolbarButton( long BtnID, VARIANT Bmp, BSTR Tips, BSTR IconFont, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| BtnID | \- идентификатор кнопки, |
| --- | --- |
| Bmp | \- идентификатор картинки, или символа шрифта, или путь к файлу, |
| ips | \- имя кнопки, |
| IconFont | \- имя шрифта. |
  
Примечание:

1\. Для использования иконок из шрифта Компас нужно передать параметр IconFont == пустой строке.

2\. Для использования шрифта библиотеки, описанного в манифесте библиотеки, нужно передать строчку полученную методом [IProceduresLibrary::IconsFont](iprocedureslibrary_iconsfont.md).

3\. Для использования картинок из ресурсов требуется установить свойство [IProcessParam::ResModule](iprocessparam_resmodule.md). Для использования шрифтовых иконок свойство [IProcessParam::ResModule](iprocessparam_resmodule.md) устанавливаться не должно.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |