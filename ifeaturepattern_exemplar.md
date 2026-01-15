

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePattern ](ifeaturepattern.md) > [IFeaturePattern - свойства ](ifeaturepattern_props.md) Exemplar - Получить экземпляр по индексу (или индексам) | Scroll [ [ [ ](ifeaturepattern_geometrypattern.md "К следующему разделу")](ifeaturepattern_props.md "На уровень выше")](ifeaturepattern_basepointtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeaturepattern.md)

Тип данных: Указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| Exemplar = Object.Exemplar( index1, index2 ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Exemplar = Object.GetExemplar( index1, index2 ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Exemplar( index1, index2, &Exemplar ) | Получить свойство |
| --- | --- |
  
Входные параметры

index1, index2 - индекс экземпляра

Примечание:

Свойство доступно только для чтения.

Значения индексов начинаются с 1.

В массиве по кривой используется один индекс (первый).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |