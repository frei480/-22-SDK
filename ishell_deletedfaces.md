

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IShell ](ishell.md) > [IShell - свойства ](ishell_propers.md) DeletedFaces - Массив удаляемых граней в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ishell_thintype.md "К следующему разделу")](ishell_propers.md "На уровень выше")](ishell_propers.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ishell.md)

Тип данных: VARIANT

Синтаксис Automation:

| DeletedFaces = Object.DeletedFaces | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.DeletedFaces = DeletedFaces | Установить свойство ([* ](1.md)) |
| DeletedFaces = Object.GetDeletedFaces() | Получить свойство ([**](2.md)) |
| Object.SetDeletedFaces( DeletedFaces ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DeletedFaces( &DeletedFaces ) | Получить свойство |
| --- | --- |
| Object.put_DeletedFaces( DeletedFaces ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать грань или массив граней, участвующих в операции оболочка.

Массив граней возвращается в виде массива SAFEARRAY граней LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |