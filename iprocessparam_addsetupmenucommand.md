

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProcessParam ](iprocessparam.md) > [IProcessParam - методы ](iprocessparam_methods.md) AddSetupMenuCommand - Добавить пункт в меню настроек процесса | Scroll [ [ [ ](iprocessparam_addspectoolbarbutton.md "К следующему разделу")](iprocessparam_methods.md "На уровень выше")](iprocessparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocessparam.md)

Синтаксис Automation:

BOOL AddSetupMenuCommand( BSTR Title, long Command, BOOL Checable );

Синтаксис COM:

HRESULT AddSetupMenuCommand( BSTR Title, long Command, BOOL Checable, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Title | \- заголовок, |
| --- | --- |
| Command | \- идентификатор команды, |
| Checable | \- FALSE - выполняемая команда, TRUE - флаг состояния. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |