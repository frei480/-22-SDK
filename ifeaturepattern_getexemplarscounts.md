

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePattern ](ifeaturepattern.md) > [IFeaturePattern - методы ](ifeaturepattern_methods.md) GetExemplarsCounts - Получить количество экземпляров | Scroll [ [ [ ](ifeaturepattern_isinitialobject.md "К следующему разделу")](ifeaturepattern_methods.md "На уровень выше")](ifeaturepattern_destroy.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeaturepattern.md)

Синтаксис Automation:

BOOL GetExemplarsCounts( long * Count1, long * Count2 );

Синтаксис COM:

HRESULT GetExemplarsCounts( long * Count1, long * Count2, BOOL * Result );

Выходные параметры:

| Count1 | \- количество экземпляров в первом направлении копирования, |
| --- | --- |
| Count2 | \- количество экземпляров во втором направлении копирования. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Примечание:

Два направления копирования имеют массивы по сетке и по концентрической сетке.

Для массивов остальных типов Count2 равен 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |