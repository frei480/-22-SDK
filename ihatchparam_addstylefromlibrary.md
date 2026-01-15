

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс IHatchParam ](ihatchparam.md) > [IHatchParam - методы ](ihatchparam_methods.md) AddStyleFromLibrary - Инициализация стиля штриховки из библиотеки стилей | Scroll [ [ [ ](iphantom2d.md "К следующему разделу")](ihatchparam_methods.md "На уровень выше")](ihatchparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ihatchparam.md)

Синтаксис Automation:

BOOL AddStyleFromLibrary( BSTR FileName, double StyleNumber);

Синтаксис COM:

HRESULT AddStyleFromLibrary( BSTR FileName, double StyleNumber, BOOL * Result );

Входные параметры:

| FileName | \- имя файла для стиля штриховки, |
| --- | --- |
| StyleNumber | \- идентификатор стиля в библиотеке. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |