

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс ICut ](icut.md) > [ICut - свойства ](icut_propers.md) ChooseBodies - Массив тел | Scroll [ [ [ ](icut_chooseparts.md "К следующему разделу")](icut_propers.md "На уровень выше")](icut_buildingtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icut.md)

Тип данных: VARIANT

Синтаксис Automation:

| ChooseBodies = Object.ChooseBodies | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ChooseBodies = ChooseBodies | Установить свойство ([* ](1.md)) |
| ChooseBodies = Object.GetChooseBodies() | Получить свойство ([**](2.md)) |
| Object.SetChooseBodies( ChooseBodies ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ChooseBodies( &ChooseBodies ) | Получить свойство |
| --- | --- |
| Object.put_ChooseBodies( ChooseBodies ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать тело или массив тел, участвующих в операции.

Массив возвращается в виде массива SAFEARRAY тел LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |