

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Таблица ](bb3106514.md) > [Интерфейс ITable ](itable.md) > [ITable - методы ](itable_methods.md) AddColumn - Добавить колонку | Scroll [ [ [ ](itable_addrow.md "К следующему разделу")](itable_methods.md "На уровень выше")](itable_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itable.md)

Синтаксис Automation:

BOOL AddColumn( long ColN,

BOOL right );

Синтаксис COM:

HRESULT AddColumn( long ColN,

BOOL right,

BOOL * PVal );

Входные параметры:

| ColN | \- номер столбца, относительно которого нужно вставить новый столбец, |
| --- | --- |
| right | \- справа (TRUE) или слева (FALSE) от указанного. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Позволяет добавить в таблицу столбец справа или слева от указанного.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |