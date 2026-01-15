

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePattern ](ifeaturepattern.md) > [IFeaturePattern - свойства ](ifeaturepattern_props.md) InstanceDeletedIndexes - Список удаленных экземпляров массива | Scroll [ [ [ ](ifeaturepattern_methods.md "К следующему разделу")](ifeaturepattern_props.md "На уровень выше")](ifeaturepattern_initialobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeaturepattern.md)

Тип данных: VARIANT

Синтаксис Automation:

| InstanceDeletedIndexes = Object.InstanceDeletedIndexes | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.InstanceDeletedIndexes = InstanceDeletedIndexes | Установить свойство ([* ](1.md)) |
| InstanceDeletedIndexes = Object.GetInstanceDeletedIndexes() | Получить свойство ([**](2.md)) |
| Object.SetInstanceDeletedIndexes( InstanceDeletedIndexes ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_InstanceDeletedIndexes( &InstanceDeletedIndexes ) | Получить свойство |
| --- | --- |
| Object.put_InstanceDeletedIndexes( InstanceDeletedIndexes ) | Установить свойство |
  
Примечания:

Возвращается массив SafeArray VT_ARRAY | VT_I4.

Свойства применяется для получения информации об удаленных копиях, а также управления составом удаленных копий.

Информация об удаленной копии выдается в виде индексов копии в узоре копирования.

В общем случае это два индекса по ортогональным осям в плоскости узора.

Для копий по кривой используется один индекс (первый).

Значения индексов начинаются с 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |