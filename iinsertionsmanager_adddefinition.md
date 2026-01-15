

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionsManager ](iinsertionsmanager.md) > [IInsertionsManager - методы ](iinsertionsmanager_methods.md) AddDefinition - Создать новое описание для фрагмента или вида | Scroll [ [ [ ](iinsertionobjects.md "К следующему разделу")](iinsertionsmanager_methods.md "На уровень выше")](iinsertionsmanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertionsmanager.md)

Синтаксис Automation:

LPDISPATCH AddDefinition( long type,

BSTR Name,

BSTR FileName );

Синтаксис COM:

HRESULT AddDefinition( ksInsertionTypeEnum type,

BSTR Name,

BSTR FileName,

IInsertionDefinition ** Result );

Входные параметры:

| type | \- тип вставки фрагмента или вида, |
| --- | --- |
| Name | \- имя вставки, |
| FileName | \- имя файла, из которого производится вставка. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс вставки фрагмента или вида [IInsertionDefinition](iinsertiondefinition.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новое описание вставки фрагмента или вида.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |