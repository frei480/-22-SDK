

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IInsert ](iinsert.md) > [IInsert - свойства ](iinsert_props.md) PathName - Полное имя элемента | Scroll [ [ [ ](iinsert_methods.md "К следующему разделу")](iinsert_props.md "На уровень выше")](iinsert_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsert.md)

Тип данных: строка

Синтаксис Automation:

| PathName = iObject.PathName() | Получить свойство ([* ](1.md)) |
| --- | --- |
| PathName = iObject.GetPathName() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_PathName (&PathName) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство позволяет получить полное имя вставки вместе с папками внутри библиотеки. Папки отделяются символом "|".

Пример "детали|литье|фланец".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |