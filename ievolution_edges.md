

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IEvolution ](ievolution.md) > [IEvolution - свойства ](ievolution_propers.md) Edges - Траектория. Массив SAFEARRAY кривых, задающих траекторию движения сечения кинематического элемента | Scroll [ [ [ ](ievolution_evolutionversion.md "К следующему разделу")](ievolution_propers.md "На уровень выше")](ievolution_bysurfacenormal.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ievolution.md)

Тип данных: VARIANT

Синтаксис Automation:

| Edges = Object.Edges | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Edges = Edges | Установить свойство ([* ](1.md)) |
| Edges = Object.GetEdges() | Получить свойство ([**](2.md)) |
| Object.SetEdges( Edges ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Edges( &Edges ) | Получить свойство |
| --- | --- |
| Object.put_Edges( Edges ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать массив кривых, задающих траекторию движения сечения кинематического элемента.

Массив возвращается в виде массива SAFEARRAY объектов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |