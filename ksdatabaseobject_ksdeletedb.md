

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


| [API интерфейсов. Версия 5](ag57940.md) > [База данных (Интерфейс ksDataBaseObject) ](ksdatabaseobject.md) > [ksDataBaseObject - методы ](ksdatabaseobject_methods.md) ksDeleteDB - Удалить блок заголовка базы данных | Scroll [ [ [ ](ksdatabaseobject_ksdisconnectdb.md "К следующему разделу")](ksdatabaseobject_methods.md "На уровень выше")](ksdatabaseobject_kscreatedb.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdatabaseobject.md)

Аналог данного метода при использовании API экспортных функций - [DeleteDB](deletedb.md).

Синтаксис Automation:

long ksDeleteDB(long db);

Входной параметр:

| db | \- указатель на объект БД. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Происходит автоматическое отсоединение базы данных и удаление всех созданных ранее запросов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |