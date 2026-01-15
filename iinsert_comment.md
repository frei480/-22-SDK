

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IInsert ](iinsert.md) > [IInsert - свойства ](iinsert_props.md) Comment - Комментарий | Scroll [ [ [ ](iinsert_inserttype.md "К следующему разделу")](iinsert_props.md "На уровень выше")](iinsert_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsert.md)

Тип данных: VARIANT

Синтаксис Automation:

| Comment = iObject.Comment | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Comment = Comment | Установить свойство ([* ](1.md)) |
| Comment = iObject.GetComment() | Получить свойство ([**](2.md)) |
| iObject.SetComment (Comment) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Comment (&Comment) | Получить свойство |
| --- | --- |
| iObject->put_Comment (Comment) | Установить свойство |
  
Примечание:

Позволяет получить и установить комментарий для вставки. Комментарий может быть многострочным. Поэтому свойство возвращает или принимает переменную типа VARIANT на безопасный массив строк SAFEARRAY (VT_ARRAY | VT_BSTR).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |